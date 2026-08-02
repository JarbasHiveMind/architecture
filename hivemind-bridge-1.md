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
  Layer-1 `source`;
- **session fidelity** (§4) — who owns the `session_id` and how the
  session contents cross the bridge;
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

---

## 4. Session fidelity

Per **OVOS-SESSION-2**, the remote peer (the client) is the **authority
for its own session state**, and the Layer-1 orchestrator holds no
cross-utterance state for a named session. The bridge **MUST** respect
that authority over the session's **contents**, but not over the
session's **name**.

HiveMind splits the session in two, and it bridges each half in a
different mode of **OVOS-BRIDGE-1 §3.4**:

- The **`session_id`** is bridged in **managing mode**
  (**OVOS-BRIDGE-1 §3.4.2**). The server owns it. The server assigns
  the `session_id` when the peer connects, at `HELLO`, and that id is
  immutable for the life of the connection. The server **MUST** stamp
  its own `session_id` on every inbound payload before injection, and
  **MUST NOT** adopt a `session_id` the peer chose.
- The **session contents**, meaning every other field the peer sends,
  are bridged in **relaying mode** (**OVOS-BRIDGE-1 §3.4.1**). When the
  payload's `session_id` matches the connection's, the server **MUST**
  preserve those fields intact, in the **OVOS-SESSION-1** wire shape
  (§4.1 of that spec), including the rule that a field may be
  **omitted but is never `null`**, where omission means "use the
  deployment default".
- **Outbound:** the server **MUST** extract the session from the Layer-1
  message and return it to the peer, so the client remains the
  authority on the next turn.

The server owns the `session_id` because that ownership is what stops
a peer from stepping into another peer's session, or into the
orchestrator's own. A peer that could name any session could read and
write state that belongs to another participant.

When an inbound payload carries a `session_id` that does not match the
connection's, the server **MUST** deny the message and report the
denial through **HIVEMIND-POLICY-1 §6**. It **MUST NOT** rewrite the
id and carry on: a silent rewrite hides a peer's attempt to reach
another session and gives the peer's own state back to it under a
different name.

A server **MUST NOT** silently drop or reshape session fields it does not
understand. Fidelity means the contents a client sent are the contents
the orchestrator sees, except for the authorized mutation of §5.

> **Implementation status (2026-08).** The reference server overwrites
> the payload's `session_id` with the connection's and continues. It
> sends no denial, so a peer that names another session cannot tell
> that its request was reshaped.

### 4.1 The reserved default session

The session id reserved as **device-local** by **OVOS-SESSION-2** is
orchestrator-owned, not client-owned. **OVOS-BRIDGE-1** itself permits
a remote participant to use that id; the restriction below is a
**Layer-2 policy this specification adds** on top of the Layer-1
contract. A remote peer **MUST NOT** be
permitted to use that reserved id unless it has been explicitly granted
administrative standing; a server **MUST** deny an unauthorized attempt to
do so (the denial flows through **HIVEMIND-POLICY-1 §6**).

> **Implementation status (2026-08).** The reference server does not
> deny this. A peer with no administrative standing reaches the
> Layer-1 bus under the reserved default session id. The requirement
> above states what a server must do, not what one does.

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

> **Implementation status (2026-08).** The reference server has no
> outbound queue. Each Layer-1 response is written to the peer's
> transport from the bus-handler thread that produced it, so two
> responses produced together race. The requirement above states what
> a server must do, not what one does.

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
- own the `session_id`, assigning it at `HELLO` and holding it
  immutable for the life of the connection (§4);
- preserve the **OVOS-SESSION-1** session contents intact across the
  boundary, inbound and outbound, when the `session_id` matches (§4);
- deny a payload whose `session_id` does not match the connection's,
  rather than rewrite it (§4);
- deny an unauthorized peer's use of the reserved default session id
  (§4.1);
- apply admission session-mutations at the bridge boundary before bus
  injection (§5);
- maintain per-peer / per-session FIFO ordering through a single
  ordered outbound queue per peer (§6).

### A server **MUST NOT**:

- alter the opaque Layer-1 payload except by the authorized session
  mutation of §5;
- write the Layer-2 allowed-types whitelist into the Layer-1 session
  object (§5);
- reshape or drop session fields it does not understand (§4);
- adopt a `session_id` the peer chose, or silently rewrite a
  mismatched one (§4).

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
