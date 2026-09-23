# Voice-OS Bridge Conformance Specification

**Spec ID:** HIVEMIND-BRIDGE-1 · **Version:** 1 · **Status:** Draft

This document defines how a HiveMind server acts as the **Layer-2 bridge**
in front of a Layer-1 voice operating system: the layering model (§2),
the identity mapping between a mesh peer and a Layer-1 `source` (§3),
session ownership and fidelity across the boundary (§4), the injection point for
admission mutations (§5), and ordering (§6).

It is the seam between the HiveMind specifications and the voice-OS
specifications. It **builds on** **HIVEMIND-MSG-1**, **HIVEMIND-NODE-1**,
and **HIVEMIND-POLICY-1**, and it **conforms to** the following Layer-1
specifications, referenced normatively by ID and version:

- **OVOS-BRIDGE-1** (Bus Bridge and Opaque Relay), version 2 — the
  Layer-1 contract a bridge MUST satisfy;
- **OVOS-SESSION-1** (Session Carrier Wire Shape), version 1 — the
  shape of the session object carried across the boundary;
- **OVOS-SESSION-2** (Session Lifecycle and State Ownership), version 1
  — the client-authority rule for session state.

The key words **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**,
**MAY**, and **RECOMMENDED** are used as in RFC 2119.

---

## 1. Scope

This specification defines:

- the **two-layer model** (§2) — HiveMind as Layer-2 over a voice OS as
  Layer-1;
- **identity mapping** (§3) — turning a mesh peer into an addressable
  Layer-1 `source`, and the Layer-1 key that targets a site (§3.4);
- **session fidelity** (§4) — who names the `session_id`, how peers
  are kept apart, and how the session contents cross the bridge;
- **mutation injection** (§5) — applying admission decisions as session
  changes at the boundary;
- **ordering** (§6).

This specification does **not** define:

- the **Layer-1 contracts themselves** — the bridge role, session wire
  shape, and state-ownership rules are defined by **OVOS-BRIDGE-1**,
  **OVOS-SESSION-1**, and **OVOS-SESSION-2**; this document defines how
  HiveMind *satisfies* them, not what they say;
- **mesh transport, encoding, or routing** — those are
  **HIVEMIND-WIRE-1**, **HIVEMIND-CRYPTO-1**, and **HIVEMIND-NODE-1**;
- the **admission logic** that produces a mutation — that is
  **HIVEMIND-POLICY-1**; this spec defines only *where* a mutation is
  applied.

---

## 2. The two-layer model

A HiveMind server sits **in front of** a Layer-1 voice OS. The two layers
divide responsibility cleanly:

- **Layer 1 (voice OS)** owns utterance handling, the intent pipeline,
  skills, and the session as a carrier of per-interaction state. It
  assumes its participants are already authenticated and authorized.
- **Layer 2 (HiveMind)** owns *who may participate and what they may
  do*: authentication (**HIVEMIND-CRYPTO-1**), admission
  (**HIVEMIND-POLICY-1**), and the mesh topology
  (**HIVEMIND-NODE-1**).

Per **OVOS-BRIDGE-1 §1**, authentication, authorization, access
control, and site policy are **explicitly out of Layer-1 scope** and
are the bridge's responsibility. HiveMind **is** that bridge: each
remote mesh peer is an **opaque external participant** that the server
terminates and injects into the Layer-1 bus as a conformant Layer-1
message.

A server **MUST** treat the Layer-1 payload of a `BUS` message
(**HIVEMIND-MSG-1 §4**) as opaque except for the boundary operations
this specification authorizes (§3–§5).

---

## 3. Identity mapping

A mesh peer is identified by mesh metadata (**HIVEMIND-MSG-1 §5**); a
Layer-1 message is routed by its own `source`/`destination` keys
(**OVOS-BRIDGE-1 §3**). The bridge maps between them.

### 3.1 Inbound `source` stamping

On injecting a peer's message into the Layer-1 bus, the server **MUST**
ensure the resulting Layer-1 message carries a **unique** identifier
for that peer in its `source`, per **OVOS-BRIDGE-1 §3.1**. When the server
fronts multiple peers, their `source` values **MUST** be distinct, so
each remote peer appears as a first-class, addressable Layer-1 entity.

### 3.2 Outbound `destination` routing

The server **MUST** observe Layer-1 messages whose `destination` names one
of its active peers and relay them back to that peer, per
**OVOS-BRIDGE-1 §3.2**. It **SHOULD** strip Layer-1 routing metadata
that is meaningless to the mesh peer before relaying.

### 3.3 Topology hiding (optional)

The server **MAY** overwrite the `source` of outbound messages with a
single generic assistant identity, hiding the mesh's internal
structure from peers, as permitted by **OVOS-BRIDGE-1 §3.2**.

### 3.4 Outbound site-targeted routing

A Layer-1 sender can not name a mesh peer: a peer identifier is
per-connection and it changes when the peer reconnects. A site
identifier is stable and a sender knows it. **HIVEMIND-MSG-1 §5**
defines what the mesh does with one. This section binds it to a
Layer-1 key.

The server **MUST** read the Layer-1 context key `target_site_id` on an
outbound message. When the key is set and is not empty, the server
**MUST** deliver the message by the routed form of **HIVEMIND-MSG-1
§5**: wrap the Layer-1 message in a `BROADCAST`, a `PROPAGATE`, or an
`ESCALATE`, copy the value onto the `target_site_id` of that envelope,
and send it under the rules of the outer type. The named site then
receives the message over any number of hops, and a node at another
site relays the envelope but does not deliver the inner message.

The server **MUST NOT** select the peers of a direct `BUS` frame by
comparing the key to the site identifier each connection declared at
`HELLO`. **HIVEMIND-MSG-1 §5** forbids this, and it delivers a
different result: a direct frame reaches only a peer connected to this
server, while the routed form reaches the site across the mesh.

The two keys are independent and a message may carry both. The server
**MUST** apply §3.2 to `destination` and this section to
`target_site_id`, and a message that carries both is delivered by
both paths.

A site identifier is a routing key, not an authorisation boundary
(**HIVEMIND-MSG-1 §5**). A server **MUST NOT** read it as permission
to reach a peer that its admission chain (**HIVEMIND-POLICY-1**) does
not permit.

When an outbound message names no active peer in `destination` and
sets no `target_site_id`, the server sends nothing. It **SHOULD** log
that the message was not delivered, with the `destination` value it
read. A silent drop makes a misaddressed message very hard to
diagnose.

---

## 4. Session fidelity

Per **OVOS-SESSION-2**, the remote peer (the client) is the **authority
for its own session state**, and the Layer-1 orchestrator holds no
cross-utterance state for a named session. The bridge **MUST** respect
that authority over the session's **contents**, and it lets the peer
name its own session, under the isolation rules below.

HiveMind splits the session in two: the **`session_id`**, which names the
session, and the **session contents**, which are every other field.

**The `session_id` is a Layer-1 (orchestrator) identity, not a Layer-2
one.** It is an OVOS-side concept — the orchestrator keys its
per-conversation state on it (**OVOS-SESSION-1**) — and HiveMind never
routes on it: a peer is addressed by its `source`/`destination` identity
(§3), never by the session it happens to carry. The two identifiers are
independent, and conflating them is the isolation bug this section
exists to prevent: two peers are free to choose the same `session_id`,
and if that name reached Layer-1 unchanged the orchestrator would merge
their conversations — the second peer reading and writing the first's
state, and answers crossing between them (**HIVEMIND-AGENT-1 §3**).

**The server therefore translates the session at the boundary.** The
server derives the Layer-1 session id from two parts: the connection's
own identity (§3), which the server already guarantees distinct, and the
`session_id` the client declared. Namespacing the client's name by the
connection makes the result unique across all live connections — two
connections that chose the same name still get different Layer-1
sessions — while preserving the client's own distinctions: a client that
varies its declared session (a bridge multiplexing several end-user
conversations over one connection, or a peer re-declaring its session)
maps each declared name to its own Layer-1 session, never collapsing
them into one. The client's chosen `session_id` is a *name the client
uses*, not the Layer-1 identity:

- **Inbound**, before a payload is placed on the Layer-1 bus, the server
  **MUST** stamp the Layer-1 session id for the name the payload declared,
  derived as above. Two connections that named the same session thus never
  resolve to the same Layer-1 identity — isolation holds by construction,
  not by hoping peers pick distinct names — and one connection's distinct
  declared names stay distinct. A connection with administrative standing
  is **exempt** (§4.1): its declared name is stamped unchanged, so an admin
  addresses orchestrator sessions directly.
- **Outbound**, the server **MUST** translate the Layer-1 session id back
  to the name the client used before returning the message, so the client
  remains the authority on its own session and sees a stable, consistent
  id across turns. The translation is a per-connection concern and does
  not leak one connection's Layer-1 id to another.
- The **session contents** — every other field the peer sends — are
  bridged in **relaying mode** (**OVOS-BRIDGE-1 §3.4.1**): the server
  **MUST** overlay the fields a message declares onto the session the peer
  established at `HELLO` (the connection's baseline) and **MUST** preserve
  them intact, in the **OVOS-SESSION-1** wire shape (§4.1 of that spec),
  where a field may be **omitted but is never `null`**. When a message
  omits a field, the server **MUST** keep the baseline value and **MUST
  NOT** substitute an orchestrator-side default in its place. A remote
  peer's location, language and units are the peer's to declare; a message
  that is silent on them is not consent to the orchestrator's own. The
  "deployment default" for a bridged peer is therefore the peer's, never
  the orchestrator's.

**Isolation is the server's job, not the naming.** The server **MUST**
guarantee that no two live connections resolve to the same Layer-1
identity, whatever ids their peers chose. Boundary translation as above
satisfies this directly; keeping distinct Layer-1 sessions is what the
rule requires, and the translation table is the mechanism. (Disambiguating
the peer `source` under §3.1 protects Layer-1 *routing*; it does not by
itself keep the Layer-1 *session* distinct, so it is not sufficient for
this rule on its own.)

A server **MUST NOT** silently drop or reshape session fields it does not
understand. Fidelity means the contents a client sent are the contents
the orchestrator sees, except for the authorized mutation of §5, and the
Layer-1↔client `session_id` translation this section requires.

### 4.1 The reserved default session and the translation exemption

The session id reserved as **device-local** by **OVOS-SESSION-2** is
orchestrator-owned. Because the server translates a peer's session at
the boundary (§4), a peer's chosen name — including that reserved id — is
mapped to the connection's own private Layer-1 session and never reaches
Layer-1 as the orchestrator's device-local session. A remote peer
**MAY** therefore use its own local default name for its session; a
satellite that treats its single conversation as "default" on its own
device needs no coordinated per-connection id, and the boundary
translation keeps it isolated from the orchestrator's device-local
session and from every other peer.

Reaching the orchestrator's own sessions — the reserved device-local
session, or any session by the exact name the orchestrator keys it under
— means being **exempt from translation**. That exemption is the
privilege the **administrative** standing grants (**HIVEMIND-POLICY-1**):
an admin connection's declared session id is stamped onto Layer-1
**unchanged**, so an admin may address the reserved default and speak
into an orchestrator session directly, while every non-admin connection
is translated and so is structurally confined to its own private
sessions. Administrative standing is therefore defined here as *may skip
session translation*, of which addressing the reserved default is one
consequence; a non-admin is never translation-exempt and never reaches
an orchestrator session by naming it.

A server that does **not** translate at all — one that stamps every
peer's chosen name onto Layer-1 unchanged — has no such exemption to
grant selectively, and **MUST** instead deny an unauthorized remote peer
the reserved id, since without translation that name would collide with
the orchestrator's own device-local session (the denial flows through
**HIVEMIND-POLICY-1 §6**). Translation with an admin exemption is the
preferred mechanism; the blanket denial is the fallback for a bridge
that does not translate.

### 4.2 Field authority

The overlay rule of §4 keeps a peer's session contents intact. It says
what the server does with a field the peer declares. It does not say
which fields the peer is entitled to declare. The session carries two
kinds of field, and authority over them runs in opposite directions.

- A **peer-owned** field describes the peer and the person at it: its
  location, its language, its unit system, and the other fields that
  state where the peer is and how it speaks. §4 gives these to the
  peer: "A remote peer's location, language and units are the peer's to
  declare". The server **MUST** carry the declared value to Layer 1
  unchanged, and **MUST NOT** put an orchestrator-side default in its
  place.
- A **node-owned** field selects what the node above does with its own
  resources. The **pipeline**, and the skill, intent and pipeline
  restrictions of §5, are node-owned. The server **MUST** keep its own
  value for such a field, and **MUST NOT** adopt a value a peer
  declared for it.

A node-owned field a peer declares is a **request up** the authority
chain (**HIVEMIND-NODE-1 §3.1**). The node above the peer is where the
request stops. The server **MUST** deny the message that carries it,
through the admission chain of **HIVEMIND-POLICY-1**, with the
registered code `session_field_forbidden`, and the denial names the
field in its `data` (**HIVEMIND-POLICY-1 §6**). The server **MUST NOT**
remove the field and admit the message: a peer whose declared pipeline
is dropped in silence receives an answer built by a pipeline it did not
ask for, and has nothing on the wire to read. A refusal the peer can
see is the requirement. A silent repair is the defect it replaces.

A policy **MAY** allow a privileged client to set a node-owned field.
The policy reads the administrative flag itself, as
**HIVEMIND-POLICY-1 §2** requires of any policy that exempts a
privileged client.

The same field travels **down** without a request. A restriction the
node injects at §5 enters the peer's session at the boundary, and the
peer honours it. Orders down are obeyed. A request up is answered at the first node
above. The downward path carries no per-peer permission
table, because the node that sends the order is the node whose
resources the order governs.

---

## 5. Mutation injection (the Layer-2 boundary)

**OVOS-BRIDGE-1 §4.1** identifies the bridge as the **injection point**
for Layer-2 access control, and **OVOS-BRIDGE-1 §3.4.1** carves out the
Layer-2 session mutation as compatible with the transparent-relay rule.
This is where **HIVEMIND-POLICY-1** mutations meet Layer-1 state.

- When an admission policy returns a mutation that restricts what the
  Layer-1 backend may do for this peer — for example injecting a set of
  blacklisted skills, intents, or pipelines — the server **MUST** apply it
  to the **session object** at the bridge boundary, **before** the
  message is placed on the Layer-1 bus, so that the orchestrator's
  pipeline honours the restriction natively.
- Such restriction fields **are** Layer-1 **session fields**
  (**OVOS-SESSION-1**): they travel inside `session` and are understood
  by the orchestrator.
- The HiveMind **allowed-types whitelist** (**HIVEMIND-POLICY-1 §4**)
  is **not** a session field. It is the Layer-2 gate, evaluated before
  the message ever reaches Layer-1, and **MUST NOT** be written into
  the session object.

This boundary is the single place where the server is permitted to alter
the otherwise-opaque Layer-1 payload, and only by the session mutations
admission produced.

---

## 6. Ordering

**OVOS-BRIDGE-1 §5** recommends (a **SHOULD** at Layer 1) that a bridge
preserve temporal order. This specification **tightens** that
recommendation: the server **MUST** preserve the temporal order of
messages for any given session or peer:

- successive messages from one peer **MUST** reach the Layer-1 bus in
  the order received;
- Layer-1 responses bound for one peer **MUST** be delivered in the
  order emitted.

To make the outbound half observable, the server **MUST** serialize
outbound delivery per peer through a single ordered queue. A server
that writes to a peer's transport from more than one thread has no
ordering guarantee to test.

This is the same per-originator FIFO guarantee the mesh maintains for
streamed answers (**HIVEMIND-NODE-1 §5**). Out-of-order delivery — for
example a stop signal overtaking the speech it was meant to interrupt —
is a conformance failure.

---

## 7. Conformance

### A server **MUST**:

- satisfy **OVOS-BRIDGE-1** for every message it injects into Layer-1
  (§2);
- stamp a unique Layer-1 `source` per peer (§3.1) and route outbound
  Layer-1 messages by `destination` (§3.2);
- deliver an outbound message that carries a `target_site_id` by the
  routed form of **HIVEMIND-MSG-1 §5** (§3.4);
- translate a **non-admin** connection's session at the boundary: derive a
  Layer-1 session id unique across live connections, stamp it on every
  inbound payload, and map it back to the name the client used on every
  outbound message (§4);
- keep two live non-admin connections from resolving to one Layer-1
  identity even when their peers chose the same session id (§4);
- exempt an **admin** connection from translation — stamp its declared
  session id unchanged, so it may address the reserved default and other
  orchestrator sessions directly (§4.1);
- preserve the **OVOS-SESSION-1** session contents intact across the
  boundary, inbound and outbound (§4);
- deny an unauthorized peer's use of the reserved default session id
  **if it does not translate the session at the boundary** (§4.1);
- carry a peer-owned session field (location, language, units)
  to Layer 1 with the value the peer declared (§4.2);
- deny, with `session_field_forbidden`, a message in which a
  non-privileged peer declares a node-owned session field (§4.2);
- apply admission session-mutations at the bridge boundary before bus
  injection (§5);
- maintain per-peer / per-session FIFO ordering through a single
  ordered outbound queue per peer (§6).

### A server **MUST NOT**:

- alter the opaque Layer-1 payload except by the authorized session
  mutation of §5;
- select the peers of a direct `BUS` frame by a site identifier (§3.4);
- write the Layer-2 allowed-types whitelist into the Layer-1 session
  object (§5);
- reshape or drop session fields it does not understand (§4);
- adopt a node-owned session field from a peer's declaration, or remove
  such a field and admit the message in silence (§4.2);
- let a peer change the name of its session after `HELLO` (§4);
- let a **non-admin** peer's chosen session id reach Layer-1 as the
  orchestrator's device-local default: translate it (§4), or, if not
  translating, deny an unauthorized peer that id (§4.1). An admin
  connection is exempt by design (§4.1).

### A server **MAY**:

- perform topology hiding by rewriting the outbound `source` (§3.3).

---

## See also

- **OVOS-BRIDGE-1** — the Layer-1 bridge contract this spec conforms
  to.
- **OVOS-SESSION-1** — the session wire shape preserved across the
  boundary.
- **OVOS-SESSION-2** — the client-authority rule for session state.
- **HIVEMIND-POLICY-1** — the admission chain whose mutations are
  injected here.
- **HIVEMIND-NODE-1** — the mesh-side FIFO and routing this ordering
  aligns with.
- **HIVEMIND-AGENT-1** — the backend on the Layer-1 side of this
  boundary, and its response-isolation contract.
