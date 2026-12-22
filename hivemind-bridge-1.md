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
  are kept apart, how the session contents cross the bridge, and which
  fields each side owns (§4.2), including the request-and-decide rule
  for a node-owned field the peer's grant lets it declare (§4.3);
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
overwrite both the `source` and the `peer` context keys with the peer
identity it minted for that connection, per **OVOS-BRIDGE-1 §3.1**. It
**MUST NOT** carry a value the peer wrote in either key. When the server
fronts multiple peers, their minted identities **MUST** be distinct, so
each remote peer appears as a first-class, addressable Layer-1 entity.

The server mints the identity. This specification does not define its
shape, and no conformance point reads anything out of it. A clause that must tell two peers apart says "the
minted identity", never a pattern.

Stamping is not a repair of a missing key. A `source` the peer supplied
is the addressing this layer exists to deny: a peer that names its own
`source` names another peer.

### 3.2 `destination` authority and outbound routing

`destination` is written at Layer 2 and read at Layer 1. It is never an
input from a peer.

**Inbound**, the server **MUST** set the `destination` of the message it
injects, and **MUST NOT** honour a value the peer sent. The value is the
identity of the **agent** that acts on the message: the name the agent
implementation was loaded under.

When the server can not name that agent, it **MUST** set a **generic
label** of its own choosing, and that label **MUST NOT** name a peer and
**MUST NOT** name a node. This specification fixes no spelling for it. An
empty agent identity means the server could not name the agent, not that
no agent will act.

The label is constrained this way because `destination` on an injected
message becomes the `source` of the replies the peer receives. A node
identity there would publish the node's own identifier to every peer,
which §3.3 forbids in the same breath, and a node identifier is the key
loop suppression reads, which **HIVEMIND-MSG-1 §5.1** keeps disjoint from
a Layer-1 routing key.

**Outbound**, the server **MUST** observe Layer-1 messages whose
`destination` names one of its active peers and relay them back to that
peer, per **OVOS-BRIDGE-1 §3.2**.

A peer that sets `destination` on the way in selects who acts for it.
§4.2 denies that for a session field, and this section denies it for a
routing key. Several shipped clients do set the key and none reads it
back, so the server discards the value and admits the message.

### 3.3 Topology hiding

The server **MUST** overwrite the `source` of every outbound Layer-1
message with a single generic node identity, as permitted by
**OVOS-BRIDGE-1 §3.2**, and **MUST NOT** pass the name of a Layer-1
component out to a peer. A peer reads nothing on the wire about which
peer or which internal component produced an answer.

### 3.4 Outbound site-targeted routing

A Layer-1 sender can not name a mesh peer: a peer identifier is
per-connection and it can change when the peer reconnects. A site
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
**session** identity, whatever ids their peers chose. This is a rule about
the session the orchestrator keys its state on, and it reads nothing out of
the shape of a peer identity (§3.1). Boundary translation as above
satisfies this directly; keeping distinct Layer-1 sessions is what the
rule requires, and the translation table is the mechanism. (Disambiguating
the peer `source` under §3.1 protects Layer-1 *routing*; it does not by
itself keep the Layer-1 *session* distinct, so it is not sufficient for
this rule on its own.)

The server **MAY** use a durable identity of the client in place of the
connection's own identity, for at most one live connection of that client
at a time. That connection **MUST** have proved the static key pinned for
the client (**HIVEMIND-CRYPTO-1 §3.5**).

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
which fields the peer is entitled to declare. The field universe is the
closed registry of **OVOS-SESSION-1 §3**, read with the unknown-field
tolerance of §2.4 of that specification. Authority over those fields
runs in two directions.

**Node-owned fields.** A node-owned field names a component of the
node's own Layer-1 stack. The set is exactly:

- `pipeline`;
- `fallback_handlers`;
- the transformer chains `audio_transformers`,
  `utterance_transformers`, `metadata_transformers`,
  `intent_transformers`, `dialog_transformers`, `tts_transformers`;
- the restriction lists `blacklisted_skills`, `blacklisted_intents`,
  `blacklisted_pipelines`, and the six
  `blacklisted_*_transformers` lists.

The server **MUST** keep its own value for a node-owned field, and
**MUST NOT** adopt a value a peer declared for it.

A registered field whose owner specification makes the orchestrator its
writer is node-owned whatever the list above says, which adds
`active_handlers` (**OVOS-PIPELINE-1 §7.1**), `converse_handlers`
(**OVOS-CONVERSE-1 §2.1**) and `response_mode` (**OVOS-CONVERSE-1
§2.2**). `persona_id` (**OVOS-PERSONA-1 §3**) is node-owned here too,
which is a deliberate change: **OVOS-PERSONA-1 §4** lets a client set it
on the initial utterance, and a remote peer that selects the persona
selects the solver the node runs and pays for, so an operator who wants
that grants the field.

**Peer-owned fields.** Every other registered field is peer-owned,
and that is the **default** for a field this section does not name.
The server **MUST** carry the declared value to Layer 1 unchanged, and
**MUST NOT** put an orchestrator-side default in its place. §4 states
the rule for three of them: "A remote peer's location, language and
units are the peer's to declare". `location` is a registered field
(**OVOS-SESSION-1 §3.5**) and is client-owned there, so the two
specifications agree.

The default is peer-owned, not node-owned, because §4 forbids the
server to drop or reshape a field it does not understand: a
node-owned default would make every future field a denial. A
specification that claims a new field the node owns **MUST** add it to
the list above.

This section governs the **session object**. `target_site_id` is a
Layer-1 message context key, not a session field, and §3.4 governs it.
`session_id` is governed by §4 and §4.1, which require the server to
stamp it, and the peer-owned default does not reach it.

**Carrying is not declaring.** A peer that returns a node-owned field the
server itself wrote into that session is not declaring it. OVOS-SESSION-2
§2.2 makes the orchestrator stateless for a named session: each inbound
Message "brings its own session snapshot", which the orchestrator "emits
forward on its response Messages", and between utterances it "holds no state
for that session". §2.5 makes the client "its own authoritative store for
that session's state", and §3.2 has a client adopt the session of an
assistant-emitted Message. The session a server returns in a reply is
therefore the session the peer sends in its next message. The rules of this
section reach a value the peer **originates**; the server's own value coming
back is the mechanism those clauses prescribe, and the server keeps it.

**Where the rule is enforced.** A node-owned field a peer declares is a
**request up** the authority chain (**HIVEMIND-NODE-1 §3.1**), and the
node above the peer is where the request stops. The rule binds **at
connection time and on each admitted message**, the two points §4.1
names for the reserved session id.

- **On an admitted message**, the server **MUST** deny the message
  through the admission chain of **HIVEMIND-POLICY-1**, with the
  registered code `session_field_forbidden`, and the denial names the
  field in its `data` (**HIVEMIND-POLICY-1 §6**).
- **At connection time**, the peer declares its baseline session in the
  `HELLO` (**HIVEMIND-CRYPTO-1 §3.3**). A `HELLO` is neither a `BUS`
  message nor a `BINARY` payload, so the chain does not run over it
  (**HIVEMIND-POLICY-1 §2**). The server **MUST NOT** take a node-owned
  field from a `HELLO` into the connection's baseline, and **MUST**
  report the refusal to the peer in the wire shape of
  **HIVEMIND-POLICY-1 §6**, with `denied_type` set to the `HELLO` wire
  string and the same code. The connection stays open: the peer is
  authenticated, and only the field is refused. This reuses the denial
  shape for an event outside the chain, as `backend_unavailable`
  already does, so a client needs one listener and not two.

The server **MUST NOT** remove the field and admit the message, or take
the rest of the `HELLO` and drop the field in silence. A peer whose
declared pipeline disappears receives answers built by a pipeline it
did not ask for, and has nothing on the wire to read. A refusal the
peer can see is the requirement. A silent repair is the defect it
replaces.

**The grant.** A credential record **MAY** name the node-owned fields
that credential may set. A peer whose record names a field sets it, at
connection time and on each message, and the rules above do not apply
to that field for that peer. The grant is **per field and per
credential**. It is **not** administrative standing: it carries none of
the privileges **HIVEMIND-POLICY-1 §2** attaches to the administrative
flag, and in particular it does not exempt the connection from the
session translation of §4.1. An operator who wants one satellite to
choose its own pipeline therefore grants that one field, and the
isolation boundary stays where §4 puts it.

The grant is how a deployment keeps a per-peer pipeline. Without it,
this section refuses a configuration that a deployment may run today,
and it refuses it in the open rather than dropping it in silence. That
is a deliberate change of behaviour, not a repair of the existing one.

**The downward direction.** The same field travels down without a
request. A restriction the node injects at §5 enters the peer's session
at the boundary, and the peer honours it. Orders down are obeyed. A
request up is answered at the first node above. The downward path
carries no per-peer permission table, because the node that sends the
order is the node whose resources the order governs.

### 4.3 The requested persona and the loaded set

`persona_id` is node-owned (§4.2), so a peer whose credential record
does not name it cannot set it, and §4.2 governs that refusal in full.
This section governs the peer whose record **does** name `persona_id`,
and only the value.

The server holds the set of persona identities it has loaded. A peer
holding the grant states one identity. These are two different things,
and the server decides between them:

- The peer's `persona_id` is a **request**. The server **MUST** treat
  it as a preference and never as an instruction, exactly as
  **OVOS-PIPELINE-1 §5.5** treats a requested `pipeline_id`.
- The server **MUST** run the requested persona when that identity is
  in the loaded set, and **MUST NOT** run one that is not.
- A requested identity outside the loaded set **MUST NOT** abort the
  message. The intersection of a single-valued request with the loaded
  set is either that persona or nothing, and nothing resolves as
  below.

When the requested identity is not loaded, the server **MUST** resolve
the session to its own value:

- to the deployment's configured `persona_id`, when the deployment has
  one; or
- to **no-persona mode** (**OVOS-PERSONA-1 §4**), by leaving
  `persona_id` absent, when it has not. Absence is the specification's
  own default and is not a failure.

The server **MUST** report the substitution to the peer, in the wire
shape of **HIVEMIND-POLICY-1 §6**, with the connection kept open, as
§4.2 already requires for a field it will not take. The `code` of that
report is **`persona_id_substituted`** (**HIVEMIND-POLICY-1 §6**), and
`data` **MUST** name the requested identity and the resolved one, or
state that the session resolved to no-persona mode. The code is
necessary because §6 points a client at `code` as the field to branch
on, and forbids parsing `reason` for control flow: a report with no
registered code gives the peer nothing to branch on, which is the
signal this section exists to give it. A silent substitution is
refused for the reason **OVOS-PIPELINE-1 §5.5** gives for the pipeline
case: a peer whose persona is replaced without a signal receives
answers from a solver it did not ask for and has nothing on the wire
to read.

The server **MUST NOT** carry the unloaded identity onward in the
session. A value no stage can serve is a promise the session cannot
keep, and **OVOS-SESSION-1 §4** would propagate it to every derived
message.

The downward direction is unchanged. A persona the node injects at §5
enters the peer's session at the boundary and the peer honours it.
Orders down are obeyed; a request up is answered by the node that owns
the solver.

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

This boundary is where an **admission decision** reaches Layer-1 state,
and admission may change nothing else in the payload. It is not the only
authorized change to the payload: the identity stamp of §3.1 and §3.2 and
the session translation of §4 are the others, and together with this
section they are the closed set. Every one of them is named in a clause. A
change no clause names is forbidden by §2.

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
- overwrite the Layer-1 `source` and `peer` keys with the peer identity it
  minted, and carry no value the peer wrote in either (§3.1);
- set the `destination` of an injected message itself, honouring no value
  the peer sent, and route outbound Layer-1 messages by `destination`
  (§3.2);
- overwrite the `source` of every outbound Layer-1 message with one
  generic node identity (§3.3);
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
- carry a peer-owned session field to Layer 1 with the value the peer
  declared, which is every registered field the node-owned list does not
  name (§4.2);
- deny, with `session_field_forbidden`, a message in which a peer
  without the grant declares a node-owned session field, and refuse the
  same field in a `HELLO` in the same wire shape while the connection
  stays open (§4.2);
- treat a granted peer's `persona_id` as a request, run it only when
  the identity is in the loaded set, resolve an unloaded identity to
  the deployment's configured `persona_id` or to no-persona mode, and
  report the substitution to the peer in the **HIVEMIND-POLICY-1 §6**
  wire shape with the connection kept open (§4.3);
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
- adopt a node-owned session field from a peer's declaration, at
  connection time or on a message, or remove such a field and continue
  in silence (§4.2);
- run a requested `persona_id` outside the loaded set, abort the
  message over it, carry the unloaded identity onward in the session,
  or substitute the server's own value without reporting it to the
  peer (§4.3);
- let a peer **rename** the session its connection declared at `HELLO`
  (§4). A **further** declared name on the same connection is a further
  Layer-1 session, not a rename: the server translates it like any other
  and never collapses it into the first (§4);
- let a **non-admin** peer's chosen session id reach Layer-1 as the
  orchestrator's device-local default: translate it (§4), or, if not
  translating, deny an unauthorized peer that id (§4.1). An admin
  connection is exempt by design (§4.1).

### A server **MAY**:

- nothing this specification lists. Topology hiding was the one entry
  here and §3.3 now requires it.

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
