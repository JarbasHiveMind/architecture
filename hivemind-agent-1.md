# Answering-Backend (Agent) Contract Specification

**Spec ID:** HIVEMIND-AGENT-1 · **Version:** 1 · **Status:** Draft

This document defines the **answering backend** — the component a server
hands an admitted message to so it can be acted on or answered. It
covers the backend's two response modes (§2), the interface a backend
implements and the bus-handling and response-isolation contract (§3), the natural-language streaming
contract for `QUERY` and `CASCADE` (§4), and the decline-and-escalate
rule (§5).

It builds on **HIVEMIND-MSG-1** (the `BUS`, `QUERY`, and `CASCADE`
messages the backend services), **HIVEMIND-NODE-1** (whose §5 streaming
envelope this document fills in), **HIVEMIND-POLICY-1** (which admits a
message before the backend ever sees it), and **HIVEMIND-BRIDGE-1**
(which governs the Layer-1 boundary when the backend is a voice OS).

The key words **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**,
**MAY**, and **RECOMMENDED** are used as in RFC 2119.

---

## 1. Scope

This specification defines:

- the **backend's place** (§2) — what a server delegates to it and in what
  modes;
- the **backend interface** (§3) — the calls a backend exposes, what a
  server does when the backend is unavailable, how a backend acts on a
  `BUS` payload, how its responses are confined to the originating
  peer, and which identifiers target a satellite when the requesting
  session has ended (§3.3);
- **natural-language streaming** (§4) — the chunk-then-terminate
  contract behind `QUERY`/`CASCADE`, including the completion control
  message;
- **declining** (§5) — what a backend does when it cannot answer.

This specification does **not** define:

- the **inner Layer-1 message semantics** — what a payload *means* to a
  voice OS is the host voice-OS specifications' concern, mediated by
  **HIVEMIND-BRIDGE-1**;
- **admission** — whether a message reaches the backend is
  **HIVEMIND-POLICY-1**; the backend operates on already-admitted
  messages;
- the **backend's internal design** — whether it is a voice-OS bus, an
  LLM persona, a media controller, or anything else; this spec fixes
  only the observable contract at the server boundary;
- **binary/audio handling** — servicing `BINARY` payloads (raw audio,
  STT, TTS) is **HIVEMIND-AUDIO-1**.

---

## 2. The backend's place

A server authenticates and admits a message, then delegates it to a single
**answering backend**. The backend is whatever turns an admitted
message into action or an answer. A server has exactly one backend bound at
a time; which one is a deployment choice and is **not** observable to
peers.

The backend services a message in one of two modes, selected by the
message's type:

- **Bus mode** — for a `BUS` payload (**HIVEMIND-MSG-1 §3**): the
  backend acts on the inner Layer-1 message and **MAY** emit Layer-1
  response messages, which the server routes back to peers (§3).
- **Query mode** — for a `QUERY` or `CASCADE` (**HIVEMIND-MSG-1 §3**):
  the backend answers a natural-language question by **streaming**
  response chunks (§4).

A backend **MUST** support bus mode. A backend **MAY** support query
mode; one that does not **MUST** decline (§5) so the server can escalate.

---

## 3. The backend interface

### 3.0 What a backend implements

A backend is a class the server loads and binds. The observable
contract has two members, one for each mode of §2:

- **Bus mode** is not a method. The backend **MUST** expose a call
  that returns a **Layer-1 bus connection** for a given peer, of the
  form `get_bus(client)`. The server places the admitted inner
  message on the connection this call returns, and it observes that
  connection for the responses of §3.1. A backend **MAY** return one
  shared connection for every peer, or one connection per peer.
- **Query mode** is a call that takes the utterance and returns an
  **iterator of answer chunks** (§4.1). A backend **MAY** omit query
  mode.

A backend declines (§5) in one of two ways, and a server **MUST**
accept both:

- the query call yields `None` as its **first** item, which means "I
  have no answer for this utterance";
- the query call raises `NotImplementedError`, which means "I have no
  natural-language capability at all".

Any further item after a first item that is not `None` is an answer
chunk. A server **MUST NOT** read a `None` in a later position as a
decline, because the stream has already begun.

### 3.1 Backend unavailability

The backend can be unreachable when a message arrives, for example
when the Layer-1 bus is down. In that case the server **MUST** return
an explicit error response to the originating peer, and **MUST NOT**
drop the message silently. The peer has already passed admission and
is waiting. A silent drop is indistinguishable to it from a lost
connection.

### 3.2 Bus handling and response isolation

In bus mode, the server places the admitted inner Layer-1 message into the
backend, carrying the originating peer's identity in the Layer-1
`source` (per **HIVEMIND-BRIDGE-1 §3.1**) and its session (per
**HIVEMIND-BRIDGE-1 §4**).

The backend **MAY** emit zero or more Layer-1 response messages. For
each response the server observes:

- The server **MUST** deliver a response **only** to the peer or peers
  named in the response's Layer-1 `destination`. A response that names
  no peer of this server is not delivered to any peer.
- A peer **MUST NOT** receive a response generated for a different
  peer. This **response isolation** is what lets many peers share one
  backend without observing each other's traffic.
- The server wraps each delivered response as a `BUS` message
  (**HIVEMIND-MSG-1**) addressed to the target peer, and **MAY**
  overwrite its `source` for topology hiding per **HIVEMIND-BRIDGE-1
  §3.3**.

Isolation is keyed on the `destination` the backend sets. A backend
that handles concurrent peers **MUST** stamp each response's
`destination` with the peer it is for; a backend that fails to do so
breaks isolation and is non-conformant.

The same isolation holds one layer out, on the mesh: an answer to a
`QUERY` or `CASCADE` reaches only the peer that asked, and only a node
that saw the request routes the answer. **HIVEMIND-MSG-1 §5.2** states
that requirement in terms of the correlation keys.

### 3.3 Targeting a satellite

A response reaches the peer that asked for it while that peer is
connected. A **scheduled** event is the case that does not fit: a
satellite asks for an alarm, the connection ends, and the answer is
produced after the satellite has reconnected under a new identity.
This section defines the identifiers a backend targets in that case,
and what the agent plugin holds to make it work.

Three identifiers are available, from coarse and stable to exact and
short-lived. A backend targets the **most exact identifier that is
still valid**:

1. **`site_id`** — every device at one site. Stable across reconnects.
2. **`site_id` with `access_key`** — every device at one site admitted
   under one credential. Stable across reconnects.
3. **`session_id`** — one device. Exact, and valid only for the
   connection it was minted on.

`peer_id` is **not** on this ladder. A node assigns it per connection and keeps it to itself. It **MUST
NOT** appear in a targeting field of any message.

**The agent plugin owns the mapping.** The plugin **MUST** keep a
mapping from the level-2 identifier, `site_id` with `access_key`, to
the session that serves it. The plugin **MUST** update that mapping
when a device reconnects. It **MUST NOT** place the level-2 identifier in
any HiveMind envelope field: the mapping is internal to the plugin, and
the wire continues to address a peer by its `source`/`destination`
identity alone (**HIVEMIND-BRIDGE-1 §4**).

The plugin **MUST NOT** change how a Layer-1 session id is derived.
**HIVEMIND-BRIDGE-1 §4** derives it from the connection's own identity,
and that derivation is unchanged by this section. The mapping defined
here sits beside it and does not replace it.

**Delivering a scheduled response.** A backend answering an event whose
requesting session is still live **MUST** target that `session_id`,
which is level 3 and reaches exactly the device that asked. When that
session is gone, the backend **MAY** target level 2, and the plugin
delivers to the session its mapping holds for that `site_id` and
`access_key`.

**What level 2 costs.** Two devices at one site admitted under one
credential share a level-2 identifier and are told apart only at level
3. A response delivered at level 2 therefore reaches both, and this is
the one case where a peer receives a response generated for another
peer. The isolation rule of §3.2 is narrowed exactly here and nowhere
else: it holds absolutely at level 3, and at level 2 it holds between
credentials rather than between devices. A deployment that needs a
scheduled response confined to one device gives that device its own
`access_key`.

---

## 4. Natural-language streaming

In query mode the backend answers a natural-language utterance by
producing an **ordered sequence of answer chunks**. This section fills
in the streaming envelope that **HIVEMIND-NODE-1 §5** requires.

### 4.1 The chunk stream

- The backend produces **zero or more** answer chunks, each a unit of
  answer text, **in order**.
- The server **MUST** relay each chunk toward the originator as it is
  produced — not buffered to the end — preserving per-originator order
  (**HIVEMIND-NODE-1 §5**, **HIVEMIND-BRIDGE-1 §6**).
- Each relayed chunk **MUST** carry the query's identifier so the
  originator can correlate chunks of concurrent queries.

### 4.2 The completion control message

When the backend has produced its last chunk, the server **MUST** send a
**completion control message** — a `BUS` message of type
**`hive.query.complete`** — toward the originator. A receiver **MUST**
treat `hive.query.complete` as the definitive end of that query's
answer and **MUST NOT** expect further chunks for it.

A server **MUST NOT** send `hive.query.complete` for a query the backend
**declined** (§5); completion marks a finished *answer*, not a finished
*attempt*.

### 4.3 `CASCADE` gathering

For a `CASCADE`, every node that can answer streams its own chunk
sequence and completion message (**HIVEMIND-NODE-1 §4**). The
originating node gathers the per-responder streams and **MAY** select
among them progressively as they arrive. A gatherer **MUST** key
collected responses by query identifier and responder, and **MUST NOT**
let the state for never-completed `CASCADE` gatherings accumulate
without limit. How that limit is enforced — eviction, timeout, or a
cap — is the implementation's choice.

---

## 5. Declining and escalation

A backend that **cannot answer** a `QUERY`/`CASCADE` — because it has no
natural-language capability, or because it produced no chunk for this
utterance — **MUST** signal a decline rather than emit an empty answer.

On a decline:

- the server **MUST NOT** send a `hive.query.complete` for that query
  (§4.2);
- the server **SHOULD** escalate the query further upstream
  (**HIVEMIND-NODE-1 §5**) so another node may answer;
- a decline is **wire-invisible** to the originator: an intermediate
  node that declines escalates silently, sending nothing back down.
  Only at the **top of the chain** — a declining node with no upstream
  to escalate to — **MUST** the originator receive an explicit error
  response, a `BUS` message of type **`hive.query.timeout`** carrying
  the query identifier (`query_id`) and `error: "no_answer"`;
- the originator **MUST** be able to distinguish "answered with empty
  content" (a completed stream of zero chunks followed by
  `hive.query.complete`) from "declined" (no completion, escalation
  instead). A backend that has *an* answer but it is empty completes;
  a backend that has *no* answer declines.

This distinction is the contract that makes escalation work: a decline
is a request for someone else to try, an empty completion is a final
answer that happens to be empty.

Because intermediate declines are silent, the originator carries its
own liveness bound: an originator that has received **neither a
further chunk, a `hive.query.complete`, nor a `hive.query.timeout`**
within a deployment-configured interval **MUST** treat the query as
failed and **MAY** re-issue it (**HIVEMIND-NODE-1 §5**). A stalled or
vanished intermediate node therefore delays a query, never strands it.

---

## 6. Conformance

### A backend **MUST**:

- support bus mode, exposing a `get_bus(client)` call that returns the
  Layer-1 bus connection for a peer (§2, §3.0);
- stamp each emitted response's `destination` with the peer it is for,
  so the server can isolate responses per peer (§3);
- target the most exact identifier still valid when answering a
  scheduled event: the requesting `session_id` while it lives, and
  `site_id` with `access_key` once it has ended (§3.3);
- in query mode, produce ordered answer chunks and let the server relay
  them incrementally (§4.1);
- decline rather than emit an empty answer when it cannot answer (§5).

### A server **MUST**:

- deliver a backend response only to the peer(s) its `destination`
  names (§3);
- keep a mapping from `site_id` with `access_key` to the session
  that serves it, update it when a device reconnects, and keep that
  identifier off the wire (§3.3);
- relay query chunks incrementally and correlate them by query id
  (§4.1);
- send `hive.query.complete` after the last chunk of an answered query,
  and **never** for a declined one (§4.2, §5);
- escalate a declined query rather than returning an empty answer (§5);
- accept both decline signals: a first yielded item of `None`, and a
  raised `NotImplementedError` (§3.0);
- return an explicit error to the originating peer when the backend is
  unavailable, rather than drop the message (§3.1).

### An originator **MUST**:

- treat a query as failed when neither a further chunk, a
  `hive.query.complete`, nor a `hive.query.timeout` arrives within a
  deployment-configured interval, and **MAY** re-issue it (§5,
  **HIVEMIND-NODE-1 §5**).

### A backend **MUST NOT**:

- emit a response without a `destination`, or addressed to a peer it is
  not answering (§3);
- place a `peer_id` in a targeting field, or target level 2 while the
  requesting session is still live (§3.3);
- emit an empty answer in place of a decline (§5).

---

## See also

- **HIVEMIND-MSG-1** — the `BUS`, `QUERY`, and `CASCADE` message types.
- **HIVEMIND-NODE-1** — the routing and streaming envelope this backend
  fills in (§5).
- **HIVEMIND-POLICY-1** — the admission that precedes the backend.
- **HIVEMIND-BRIDGE-1** — the Layer-1 boundary, identity stamping, and
  session handling when the backend is a voice OS.
- **HIVEMIND-AUDIO-1** — servicing audio `BINARY` payloads (STT/TTS).
