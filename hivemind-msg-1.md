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
| `payload` | yes, except `PING` | The content carried by this message (§4). For a control type it may carry no control field, and "empty" then means the empty object `{}` and nothing else (§4). A `PING` **MAY** omit the key, and a receiver reads an absent key as `{}` (§4). |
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
| `HELLO` | `hello` | bidirectional | Announce a node's identity: the server sends it unencrypted immediately on connect and again, encrypted, to confirm the session; the node sends its own after key establishment (**HIVEMIND-CRYPTO-1 §3.3**). |
| `BUS` | `bus` | bidirectional | Carry one Layer-1 bus message — the most common type. The payload is the unit a node wants handled. |
| `SHARED_BUS` | `shared_bus` | server → node | Passively share a Layer-1 bus event with a node, without expecting it to be handled as a request. |
| `BROADCAST` | `broadcast` | server → downstream | Deliver the inner message to every directly connected downstream node. |
| `PROPAGATE` | `propagate` | any → neighbours | Forward the inner message to every connected node, both downstream and upstream. |
| `ESCALATE` | `escalate` | node → upstream | Forward the inner message up the authority chain toward the top of the mesh. |
| `QUERY` | `query` | node → upstream | Pose a natural-language query; the mesh streams answer chunks back and stops at the first node able to answer. |
| `CASCADE` | `cascade` | server → mesh | Distribute a query across the mesh and gather responses from every node (responses optional). |
| `PING` | `ping` | bidirectional | Map and keepalive: travels wrapped in a `PROPAGATE` to discover reachable nodes (§4). |
| `INTERCOM` | `intercom` | peer ↔ peer | An end-to-end signed/encrypted message addressed to a specific peer, opaque to the nodes that forward it (**HIVEMIND-CRYPTO-1**). |
| `RENDEZVOUS` | `rendezvous` | node ↔ rendezvous | Exchange via a rendezvous node when peers cannot connect directly (§4). A node that holds no mailbox answers rather than dropping the frame, so a peer can tell "no mail" from "wrong node". |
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

A node **MUST** forward or ignore a payload it does not understand,
and it **MUST NOT** stop its own handler over it. After `Split()`
(**HIVEMIND-CRYPTO-1 §3.5**), a node **MUST** drop a message it cannot
read as a HiveMessage — an authenticated, fully reassembled message
that does not decode to an envelope (§2, **HIVEMIND-WIRE-1 §3–§4**), or
whose `msg_type` is not in the registry — and **MUST** keep the
connection open. A transport message that fails authentication or is
not a Noise transport message, and a malformed segment sequence, are
fatal transport errors (**HIVEMIND-CRYPTO-1 §3.5**, **HIVEMIND-WIRE-1
§7**), not unreadable messages. Before `Split()` a node accepts only
`HANDSHAKE` and `HELLO`, so an unreadable frame there closes the
connection as a malformed `HANDSHAKE` or `HELLO` does (§4). Rejecting a
message under §4 rejects that message, and of the §4 rejections only a
malformed `HANDSHAKE` or `HELLO` closes the connection. The registry
is closed, so an application extension goes in the payload of an
existing type, never in a new outer type.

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
- For `INTERCOM`, the payload is a **JSON object** carrying a
  ciphertext encrypted to the target peer's public key and a signature
  made by the originator (**HIVEMIND-CRYPTO-1 §4**). A forwarding node
  **MUST** treat the object as **opaque**: it routes by the envelope
  metadata (§5) and **MUST NOT** decrypt, read into, or rewrite it.
  The payload is never absent and never the empty object, because
  neither carries a ciphertext or a signature, and
  **HIVEMIND-CRYPTO-1 §4** requires a node to refuse any `INTERCOM`
  form that is not a signed ciphertext: a check that guards only the
  encrypted form is evaded by sending another one. This specification
  fixes the payload as an object and leaves the **names** of the keys
  inside it to **HIVEMIND-CRYPTO-1**, which owns the end-to-end layer.
- For `RENDEZVOUS`, the payload is a **JSON object** naming the outcome
  of one mailbox exchange. A reply carries `status`, which is `"ok"` or
  `"error"`; an error reply carries `reason`; and every reply carries
  `mailbox_node`, the identifier of the node that answered, which is
  `null` when that node has no identity yet. A peer compares
  `mailbox_node` to tell whether a depositor and a collector reached
  the same dead drop, and two `null` values **MUST NOT** compare equal
  for that purpose.
- For `HANDSHAKE`, `HELLO`, and `PING`, the payload is a **JSON
  object** (a plain mapping, **not** a nested HiveMessage) that carries
  only the control fields those types require, and **MAY** be the
  empty object `{}`. Empty means `{}` and nothing else: a payload that
  is `null`, a string, a number, an array, or a boolean carries no
  control field and is **malformed**. A receiver **MUST** close the
  connection on a `HANDSHAKE` or `HELLO` whose payload is not a JSON
  object, and **MUST NOT** substitute the empty object for it: the
  payload bytes of the cleartext `HELLO` and `HANDSHAKE` are prologue
  input (**HIVEMIND-CRYPTO-1 §3.3**), and a repaired payload is not the
  one the sender bound. A sender that has no control field to carry emits
  `{}`. A `PING` is the one type whose frame **MAY** omit the
  `payload` key, and a receiver **MUST** read the absent key as `{}`:
  a `PING` frame is the whole message, and an absent key there is the
  shape of the frame and not a lost value. A receiver **MUST** close
  the connection on a `HANDSHAKE` or a `HELLO` whose frame omits the
  key.

  A `PING` payload carries `flood_id`, `peer`, `site_id`, and
  `timestamp`. Of these, `flood_id` and `peer` are **required when
  present**: each **MUST** be a non-empty string. A receiver **MUST**
  ignore a `PING` whose payload has no such `flood_id`, or no such
  `peer`, and **MUST NOT** answer it. An empty `{}` payload names no
  peer, so the same rule applies to it. `site_id` and `timestamp` are
  **OPTIONAL**, and a receiver **MUST NOT** refuse a `PING` because
  one of them is absent.

  A `PING` travels **wrapped inside a `PROPAGATE`**; a responder replies
  with its own `PING` carrying the same `flood_id` (likewise
  `PROPAGATE`-wrapped), and nodes deduplicate by already-seen
  `flood_id`.

The word **is** in the first two entries is a requirement of form, not
a description. The empty object `{}` is not an envelope of either kind:
it carries nothing at all, so it is neither a Layer-1 bus message nor a
HiveMessage. So a `BUS`, `SHARED_BUS`, `BROADCAST`, `PROPAGATE`,
`ESCALATE`, `QUERY` or `CASCADE` whose payload is `{}` is
**malformed**, and a receiver **MUST** reject it as it rejects an
absent payload. The same holds for any payload that is not an object
on these types: `null`, a string, a number, a boolean, an array.
Emptiness is permitted only where §4 gives a type a payload that may be
the empty object, which is `HANDSHAKE`, `HELLO` and `PING`. A receiver
**MUST NOT** admit an empty payload on one of the seven types above and
leave the failure to a later reader of the inner message.

This is a check on the **container**, and it is the only one a node
makes on a `BUS` or `SHARED_BUS` payload. A node **MUST NOT** go
further and test the fields of a Layer-1 bus message that is an
object: that envelope belongs to the host voice OS, and
**HIVEMIND-BRIDGE-1 §2** requires a server to treat it as opaque
except for the boundary operations that specification authorizes.
Conformance to the Layer-1 envelope is owed where the bridge injects
the message, not on this wire. For the five routing types the nested
envelope is a HiveMessage, which this specification owns, so a
receiver **MAY** check its `msg_type` (§2).

These rules, and the word **opaquely** in the first entry, bind a node
that receives, carries, or forwards a payload. This specification does
not constrain what a node declines to **originate**: a sender that
refuses to build a payload it judges malformed removes no message
another node was entitled to receive, so the refusal is not a
conformance point here, and this specification neither requires nor
forbids it.

A node **MUST NOT** inspect or rewrite the inner payload of a wrapped
routing message except where another HiveMind specification explicitly
permits it. The permitted changes are a closed set, and every one of them
is at the Layer-1 boundary **HIVEMIND-BRIDGE-1** defines: the identity
stamp of its §3.1 and §3.2, the session translation of its §4, and the
policy mutations of **HIVEMIND-POLICY-1** applied at its §5. A node that
is not that boundary changes nothing.

---

## 5. Routing metadata

As a message crosses the mesh, a node attaches provenance and routing
metadata to the envelope. The following keys are normative where
present:

- **`source_peer`** — an identifier for the immediate peer that handed
  this message to the current node. A node **MUST** set this when it
  cannot otherwise be derived from the connection. On a message that
  crosses into Layer-1, `source_peer` and the Layer-1 `source` carry the
  same minted peer identity (**HIVEMIND-BRIDGE-1 §3.1**).
- **`target_peers`** — the peers the sender addresses the message to.
  An empty list means the message is not restricted to named peers.
- **`target_site_id`** — a **site** identifier. When it is set, only a
  node whose own site identifier is equal **MUST** deliver the inner
  message to its Layer-1 bus. A node with a different site identifier
  **MUST NOT** deliver it. Site targeting restricts *delivery*, not
  *travel*: a `BROADCAST`, a `PROPAGATE`, or an `ESCALATE` carrying a
  `target_site_id` still traverses the mesh under the rules of its
  outer type, so the message reaches the named site over any number of
  hops. The key is read from the **outer** envelope, so a node that
  builds a new envelope for the next hop **MUST** copy
  `target_site_id` onto it. A node that drops the key while relaying
  makes the message undeliverable one hop later.

  A node declares its own site identifier, and nothing binds it to the
  node's credentials. A site identifier is therefore a **routing key**,
  not an authorisation boundary. A server **MUST NOT** select the
  recipient of a `BUS` message by a site identifier: a `BUS` message
  addressed to one peer is addressed by that peer's identifier in
  `target_peers`. Site targeting gives no confidentiality, because
  every node on the path of a routing message receives its envelope.

  When `target_site_id` is not set, or is empty, on a `BROADCAST`, a
  `PROPAGATE`, or an `ESCALATE`, no site identifier is equal to it.
  A node **MUST NOT** deliver the inner `BUS` message of that envelope
  to its Layer-1 bus. The node still relays the envelope under the
  rules of its outer type. An unset key does not mean "every site".

  A sender that wants a `BUS` message on the bus of a node sets that
  node's site identifier on the routing envelope. The other route is a
  direct `BUS` frame, not wrapped in a routing type, addressed by the
  node's identifier in `target_peers`. On a `BROADCAST`, a `PROPAGATE`,
  or an `ESCALATE`, `target_peers` does not cause delivery of the inner
  `BUS` message. This rule is about the inner `BUS` message only. It
  does not change how a node handles an inner `PING` or `INTERCOM`.

  The `target_site_id` rules in this item govern **routed** messages
  only, the wrapped types named above. A node that receives a directly
  addressed `BUS` or `INTERCOM` frame **MUST** ignore any
  `target_site_id` on it and deliver it normally: the sender chose this
  node by choosing this connection, so there is no fan-out for a site
  to restrict.
- **`route`** — the ordered list of **hops** the message has traversed
  (§5.1).
- **`query_id`**, **`originator_peer`**, **`responder_peer`**, and
  **`is_response`** — the correlation keys that tie an answer to the
  question that drew it (§5.2).

### 5.1 Route hops

A hop is a **structured entry**, not a bare string. It carries a
`source` field naming the writer of the hop, and a `targets` list
recording the peers the message was addressed to when the hop was
written. `targets` is provenance: a receiver **MUST NOT** make a
delivery decision from it.

The mesh writes **two kinds of hop** into the one `route` list, for
two disjoint purposes. A node **MUST** write both, and **MUST NOT**
collapse them into one:

- A **return-path hop**, written when a message arrives, whose
  `source` is the **per-connection peer identifier** of the link the
  message came in on. The chain of these hops is the path an answer
  walks backwards to reach the peer that asked (§5.2).
- A **node-identity hop**, written immediately before a routing
  message (`PROPAGATE`, `ESCALATE`, `CASCADE`, `PING`) is forwarded,
  whose `source` is the forwarding node's **public key**
  (**HIVEMIND-CRYPTO-1 §2**). This is the hop that loop suppression
  reads, and the only one it reads.

The two identifier spaces **MUST NOT** overlap: a public key is never
also a per-connection peer identifier, and a per-connection peer
identifier is never also a public key. That separation is what lets
one list serve both roles. A loop check therefore never matches a
return-path hop, and a return walk never resolves a node-identity hop.
A node that writes only one kind of hop emits a `route` that another
node can not walk back, or can not read for loops.

The loop-detection identifier **MUST** be **unique to the node** and
**stable across connections**. A node's public key satisfies both. A
per-connection peer name **MUST NOT** be used for it: such names are
assigned per link and deployments routinely leave every node on the
same default, so loop detection keyed on them makes each node read
every other node's hop as its own and drop legitimate traffic at the
second hop.

A node **MUST NOT** forward a routing message whose `route` already
contains a node-identity hop naming it.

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

### 5.2 Query and cascade correlation

A `QUERY` or a `CASCADE`, and every answer it draws, are correlated by
metadata on the **outer** envelope:

| Key | Written by | Meaning |
|---|---|---|
| `query_id` | the node that first admits the request | Identifies one question and every answer to it. A node that receives a request carrying none **MUST** mint one before it forwards or answers. |
| `originator_peer` | the node that first admits the request | Names the peer that asked. A node that receives a request carrying none **MUST** set it to the peer the request arrived from. |
| `responder_peer` | the answering node | Names the node that produced this answer. |
| `is_response` | the answering node | True on an answer. Absent or false on a request. |

`is_response` is the key a node reads **first**. An envelope carrying
it is an answer: the node **MUST** route it back toward the asker and
**MUST NOT** treat it as a fresh request to admit, answer, or fan out.

An answer is routed by this order:

1. If `originator_peer` names a directly connected peer, deliver it to
   that peer.
2. Otherwise walk `route` from the most recent hop backwards and
   deliver the answer to the first return-path hop (§5.1) that names a
   directly connected peer other than the one the answer arrived from.

An answer's `originator_peer` and `query_id` are claims written by the
answering node, not proof: any peer can write them. A node **MUST**
route an answer only when it holds outstanding correlation state for
that answer's `query_id` and `originator_peer` — that is, only when
this node admitted or forwarded the matching request and recorded its
return path (§5.1). An answer the node holds no such state for **MUST**
be dropped, not routed: honoring an unbacked `originator_peer` would
let any peer deliver an answer — and the Layer-1 payload it carries —
to any other peer it names. This is the
mesh-level form of the response isolation **HIVEMIND-AGENT-1 §3.2**
requires within a single node. Only a node on a request's path holds
this state, so only such a node routes that request's answers; a node
that has released the state before the answer arrives treats the
answer as unbacked and drops it. A node delivers the answer to the
return path it recorded, not to a peer named by the answer's own
`originator_peer` or `route`: those fields are provenance a node
**MAY** use to select a candidate hop, but the recorded return path is
what authorizes the send. A node that treats the answer's own
addressing as the authorization — rather than as a candidate to check
against what it recorded — reopens the forgery this binding closes.
How long a node retains outstanding state, and how it is stored, are
implementation choices.

A node **MUST** carry `query_id`, `originator_peer`, and `is_response`
unchanged on every answer it emits or relays, and **MUST** set
`responder_peer` to itself on an answer it produces. Without them an
answer has no return path and the asker can not match it to its
question. Answering the same question twice is prevented by loop
suppression (§5.1), not by these keys.

These keys are about **mesh delivery**. They are distinct from any
routing keys carried inside a wrapped Layer-1 payload; a node **MUST
NOT** conflate the two. The relationship between mesh-level identity
and Layer-1 routing keys is defined in **HIVEMIND-BRIDGE-1 §3.1** and
**§3.2**, which give the server sole authority over the Layer-1 `source`,
`peer` and `destination` keys.

---

## 6. Conformance

### A node **MUST**:

- represent every message as a `msg_type` + `payload` (+ optional
  `context`) envelope (§2);
- recognize exactly the message types in the registry (§3) and reject
  as unroutable any message whose `msg_type` is unknown;
- drop a message it cannot read as a HiveMessage after `Split()`, and
  keep the connection open (§3);
- close the connection on a `HANDSHAKE` or `HELLO` whose payload is not
  a JSON object, and never substitute `{}` for it (§4);
- close the connection on a `HANDSHAKE` or `HELLO` whose frame carries
  no `payload` key, and read an absent `payload` key on a `PING` frame
  as `{}` (§2, §4);
- reject a `BUS`, `SHARED_BUS`, `BROADCAST`, `PROPAGATE`, `ESCALATE`,
  `QUERY` or `CASCADE` whose payload is the empty object, which is
  neither a Layer-1 bus message nor a HiveMessage (§4);
- ignore a `PING` whose payload has no non-empty `flood_id` and no
  non-empty `peer`, and answer no such `PING` (§4);
- preserve the inner envelope of a wrapped routing message unchanged
  while forwarding (§4);
- record a return-path hop naming the link a message arrived on, and a
  node-identity hop keyed on its own public key before it forwards a
  routing type, keeping the two identifier spaces disjoint (§5.1);
- suppress the onward relay of a routing message whose `route` already
  carries a node-identity hop naming it, while still delivering that
  message locally (§5.1);
- copy `target_site_id` onto any new envelope it builds while relaying,
  and deliver a site-targeted inner message to its own bus only when
  the site identifier matches (§5);
- deliver a directly addressed `BUS` or `INTERCOM` frame without regard
  to any `target_site_id` on it (§5);
- route an envelope marked `is_response` back toward its
  `originator_peer`, and carry `query_id`, `originator_peer`, and
  `is_response` unchanged (§5.2).

### A node **MUST NOT**:

- re-purpose a registry type for a routing intent other than the one
  defined here (§3);
- close a connection over a payload it does not understand, or over an
  unreadable message after `Split()` (§3), other than a malformed
  `HANDSHAKE` or `HELLO` (§4);
- rewrite a wrapped inner payload except where another HiveMind
  specification permits it (§4);
- refuse a `PING` because its payload has no `site_id` or no
  `timestamp` (§4);
- test the fields of a `BUS` or `SHARED_BUS` payload that is an
  object; that envelope belongs to the host voice OS and is opaque on
  this wire (§4, **HIVEMIND-BRIDGE-1 §2**);
- key loop detection on a per-connection peer name (§5.1);
- make a delivery decision from a hop's `targets` list (§5.1);
- relay a message it has rejected or failed to authenticate (§5.1);
- treat an envelope marked `is_response` as a fresh request (§5.2);
- deliver to its own bus the inner `BUS` message of a `BROADCAST`,
  `PROPAGATE`, or `ESCALATE` that has no `target_site_id`, or an empty
  one (§5);
- select the recipient of a `BUS` message by a site identifier, or
  treat a site identifier as an authorisation boundary (§5).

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
