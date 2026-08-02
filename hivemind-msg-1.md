# HiveMessage Envelope and Message Types Specification

**Spec ID:** HIVEMIND-MSG-1 · **Version:** 1 · **Status:** Draft

This document defines the **HiveMessage** — the single unit of
communication exchanged between nodes of a HiveMind mesh. It covers
the envelope structure (§2), the registry of message types and their
routing semantics (§3), the payload conventions (§4), and the routing
metadata a node attaches as a message crosses the mesh (§5).

It is the foundation for the other HiveMind specifications:
**HIVEMIND-WIRE-1** defines how a HiveMessage is encoded for
transport, **HIVEMIND-CRYPTO-1** how it is authenticated and
encrypted, and **HIVEMIND-NODE-1** how the message types defined here
are routed through a multi-node topology.

The key words **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**,
**MAY**, and **RECOMMENDED** are used as in RFC 2119.

---

## 1. Scope

This specification defines:

- the **HiveMessage envelope** (§2) — the three-field structure every
  message shares;
- the **message-type registry** (§3) — the closed set of message
  types and what each one means for routing;
- **payload conventions** (§4) — what a payload may carry and how
  nested and wrapped payloads work;
- **routing metadata** (§5) — the per-hop fields a node attaches.

This specification does **not** define:

- **wire encoding** — how an envelope is serialized to bytes, JSON
  encodings, or the binary framing layout are defined in
  **HIVEMIND-WIRE-1**;
- **authentication and encryption** — the handshake, ciphers, and
  end-to-end peer encryption are defined in **HIVEMIND-CRYPTO-1**;
- **routing behaviour across nodes** — how `BROADCAST`, `PROPAGATE`,
  `ESCALATE`, `CASCADE`, and `QUERY` traverse a topology is defined in
  **HIVEMIND-NODE-1**;
- **admission control** — whether a node is permitted to send a given
  message type is defined in **HIVEMIND-POLICY-1**;
- the **inner Layer-1 payload** — when a HiveMessage wraps a voice-OS
  bus message, that inner message's shape is governed by the voice-OS
  specifications (see **HIVEMIND-BRIDGE-1**), not by this document.

---

## 2. The envelope

A **HiveMessage** is an envelope with three fields:

| Field | Required | Meaning |
|---|---|---|
| `msg_type` | yes | A value from the message-type registry (§3). |
| `payload` | yes | The content carried by this message (§4). May be empty for control types such as `PING`. |
| `context` | no | Routing and provenance metadata (§5). |

`msg_type` is the **only** field a receiver may rely on to decide how
to handle a message. A receiver **MUST** treat a message whose
`msg_type` is not in the registry as unroutable and **MUST NOT**
attempt to interpret its payload.

The envelope is **transport-agnostic**: the same three-field structure
is preserved whether the message travels as a JSON object or as a
binary frame (**HIVEMIND-WIRE-1**).

---

## 3. Message-type registry

The set of message types is **closed**: a conformant node recognizes
exactly the types below. Each type fixes a routing intent; the
node-level routing rules are normative in **HIVEMIND-NODE-1**, and are
summarized here only to give each type its meaning.

Each type has a **canonical wire string** — the value carried in the
`msg_type` field of a JSON-framed message (**HIVEMIND-WIRE-1 §3**).
The strings below are **normative**: a sender **MUST** emit exactly the
listed string and a receiver **MUST** match it exactly.

| Type | Wire string | Typical direction | Meaning |
|---|---|---|---|
| `HANDSHAKE` | `shake` | bidirectional | Negotiate the session cipher and keys on connect. Carries no application payload. |
| `HELLO` | `hello` | bidirectional | Announce a node's identity: the server sends it unencrypted immediately on connect; the node sends its own after key establishment (**HIVEMIND-CRYPTO-1 §3.1**). |
| `BUS` | `bus` | bidirectional | Carry one Layer-1 bus message — the most common type. The payload is the unit a node wants handled. |
| `SHARED_BUS` | `shared_bus` | server → node | Passively share a Layer-1 bus event with a node, without expecting it to be handled as a request. |
| `BROADCAST` | `broadcast` | server → downstream | Deliver the inner message to every directly connected downstream node. |
| `PROPAGATE` | `propagate` | any → neighbours | Forward the inner message to every connected node, both downstream and upstream. |
| `ESCALATE` | `escalate` | node → upstream | Forward the inner message up the authority chain toward the top of the mesh. |
| `QUERY` | `query` | node → upstream | Pose a natural-language query; the mesh streams answer chunks back and stops at the first node able to answer. |
| `CASCADE` | `cascade` | server → mesh | Distribute a query across the mesh and gather responses from every node (responses optional). |
| `PING` | `ping` | bidirectional | Map and keepalive: travels wrapped in a `PROPAGATE` to discover reachable nodes (§4). |
| `INTERCOM` | `intercom` | peer ↔ peer | An end-to-end signed/encrypted message addressed to a specific peer, opaque to relays (**HIVEMIND-CRYPTO-1**). |
| `RENDEZVOUS` | `rendezvous` | node ↔ rendezvous | Reserved for exchange via a rendezvous node when peers cannot connect directly. |
| `THIRDPRTY` | `3rdparty` | any | User-land message with no mesh-defined semantics; nodes that do not understand it **MUST** ignore it rather than error. |
| `BINARY` | `bin` | bidirectional | A container for raw bytes (audio, image, file). The handling instruction travels alongside the bytes, not in the byte stream (**HIVEMIND-WIRE-1 §4**). |

A node **MUST NOT** silently re-purpose a registry type for a
different routing intent. New routing intents are introduced by adding
a type to this registry in a new version of this spec, never by
overloading an existing one.

This registry is the **canonical** set of types. `PONG` is **not** a
type: keepalive is served by the bidirectional `PING`. Not every type
has a compact binary encoding — `INTERCOM` is carried only as a
text-encoded frame; the binary-coverage rules are normative in
**HIVEMIND-WIRE-1 §4.2–§4.3**.

`THIRDPRTY` is the sanctioned extension point for application-specific
traffic: a node **MUST** forward or ignore an unrecognized
`THIRDPRTY` payload but **MUST NOT** reject the connection over it.

---

## 4. Payload

The `payload` carries the content a message exists to deliver. Its
form depends on `msg_type`:

- For `BUS` and `SHARED_BUS`, the payload is a single **Layer-1 bus
  message** — an envelope of the host voice OS, carried opaquely. The
  bridge that injects it is governed by **HIVEMIND-BRIDGE-1**.
- For `BROADCAST`, `PROPAGATE`, `ESCALATE`, `QUERY`, and `CASCADE`,
  the payload is **itself a HiveMessage** (a nested envelope)
  whose `msg_type` is typically `BUS`. The outer type expresses *how
  to route*; the inner type expresses *what to do on arrival*. A node
  that admits the outer message **MUST** preserve the inner envelope
  unchanged while routing.
- For `BINARY`, the payload is an opaque byte string with an
  associated handling instruction (**HIVEMIND-WIRE-1 §4**).
- For `HANDSHAKE`, `HELLO`, and `PING`, the payload carries only the
  control fields those types require, and **MAY** be empty. A `PING`
  payload is a plain mapping — **not** a nested HiveMessage — carrying
  `flood_id`, `peer`, `site_id`, and `timestamp`. A `PING` travels
  **wrapped inside a `PROPAGATE`**; a responder replies with its own
  `PING` carrying the same `flood_id` (likewise `PROPAGATE`-wrapped),
  and nodes deduplicate by already-seen `flood_id`.

A node **MUST NOT** inspect or rewrite the inner payload of a wrapped
routing message except where another HiveMind specification explicitly
permits it (for example, the policy mutations of
**HIVEMIND-POLICY-1**, applied at the boundary defined by
**HIVEMIND-BRIDGE-1**).

---

## 5. Routing metadata

As a message crosses the mesh, a node attaches provenance and routing
metadata to the envelope's `context`. The following keys are normative
where present:

- **`source_peer`** — an identifier for the immediate peer that handed
  this message to the current node. A node **MUST** set this when it
  cannot otherwise be derived from the connection.
- **`route`** — the ordered list of **hops** the message has traversed.
  Each hop is a structured entry, not a bare string: it records at
  least the forwarding node in a `source` field, so that a response can
  be walked back along the recorded path. A node that forwards a
  routing message (`PROPAGATE`, `ESCALATE`, `CASCADE`, `PING`) **MUST**
  append a hop naming itself and **MUST NOT** forward a message whose
  `route` already contains a hop naming it, to prevent loops.

  The identifier a node writes into `source` for loop detection **MUST**
  be **unique to that node** and **stable across connections**. A node's
  **public key** (**HIVEMIND-CRYPTO-1 §2**) satisfies both and is the
  identifier to use. A per-connection peer name **MUST NOT** be used
  for this purpose: such names are assigned per link and deployments
  routinely leave every node on the same default, so loop detection
  keyed on them makes each node read every other node's hop as its own
  and drop legitimate traffic at the second relay.

  Loop suppression gates **forwarding only**. A node that receives a
  routing message already naming it in `route` **MUST** still deliver
  that message locally — inject it on its own bus, answer the cascade,
  record the ping — and **MUST** suppress only the onward fan-out to
  peers and the forward upstream. Dropping the message outright would
  discard traffic the node is the intended recipient of; the loop is
  broken by refusing to *relay* it again, not by refusing to *see* it.

  A rejected or unauthenticated message **MUST NOT** be relayed as a
  side effect of being refused. Where an implementation signals "not
  addressed to me, keep relaying" separately from "handled", a refusal
  is **handled** — the frame is consumed and dropped. Treating a
  refusal as "keep relaying" turns a security control into an
  amplifier.
- **`destination`** — when present, names the peer a response is bound
  for. A node **MUST** use it to route responses back toward the
  originator.

These keys are about **mesh delivery**. They are distinct from any
routing keys carried inside a wrapped Layer-1 payload; a node **MUST
NOT** conflate the two. The relationship between mesh-level identity
and Layer-1 routing keys is defined in **HIVEMIND-BRIDGE-1 §3**.

---

## 6. Conformance

### A node **MUST**:

- represent every message as a `msg_type` + `payload` (+ optional
  `context`) envelope (§2);
- recognize exactly the message types in the registry (§3) and reject
  as unroutable any message whose `msg_type` is unknown;
- preserve the inner envelope of a wrapped routing message unchanged
  while forwarding (§4);
- append a hop naming itself to `route`, keyed on an identifier unique
  to the node and stable across connections — its public key — when
  forwarding a routing type (§5);
- suppress the onward relay of a routing message whose `route` already
  names it, while still delivering that message locally (§5).

### A node **MUST NOT**:

- re-purpose a registry type for a routing intent other than the one
  defined here (§3);
- reject a connection over an unrecognized `THIRDPRTY` payload (§3);
- rewrite a wrapped inner payload except where another HiveMind
  specification permits it (§4);
- key loop detection on a per-connection peer name (§5);
- relay a message it has rejected or failed to authenticate (§5).

---

## See also

- **HIVEMIND-WIRE-1** — encoding and binary framing of the envelope.
- **HIVEMIND-CRYPTO-1** — handshake, identity, and `INTERCOM`
  end-to-end encryption.
- **HIVEMIND-NODE-1** — node roles and the routing rules for each
  message type.
- **HIVEMIND-POLICY-1** — admission control over message types.
- **HIVEMIND-BRIDGE-1** — how a `BUS` payload crosses into a Layer-1
  voice-OS bus.
