# Transport Bindings Specification

**Spec ID:** HIVEMIND-TRANSPORT-1 · **Version:** 1 · **Status:** Draft

This document defines the **transport contract** — the obligations any
carrier must meet to move HiveMessages between nodes (§2) — and the
**bindings** for the specific transports HiveMind defines: WebSocket
(§3), HTTP polling (§4), MQTT (§5), and Usenet (§6).

It sits **below** **HIVEMIND-WIRE-1** (which fixes the bytes a transport
carries) and **HIVEMIND-CRYPTO-1** (which encrypts those bytes): a
transport carries opaque, already-encrypted frames and never interprets
them.

The key words **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**,
**MAY**, and **RECOMMENDED** are used as in RFC 2119.

---

## 1. Scope

This specification defines:

- the **transport contract** (§2) — what any carrier must provide:
  byte-stream delivery, a connection lifecycle, per-peer ordering, and
  opacity — with reconnection (§2.1) and the per-credential concurrency
  limit (§2.2);
- the **WebSocket binding** (§3) — the reference transport;
- the **HTTP polling binding** (§4);
- the **MQTT binding** (§5);
- the **Usenet binding** (§6).

This specification does **not** define:

- the **frame bytes** — those are **HIVEMIND-WIRE-1**; a transport
  moves them without parsing;
- **encryption or the handshake** — those are **HIVEMIND-CRYPTO-1**;
  the handshake runs *over* a transport once connected;
- **routing** — what a node does with a delivered message is
  **HIVEMIND-NODE-1**.

---

## 2. The transport contract

A **transport binding** is a carrier that moves HiveMessage frames
between two nodes. Any transport, to be conformant, **MUST** provide:

- **Byte-stream delivery.** It **MUST** carry the opaque frame bytes
  produced by **HIVEMIND-WIRE-1**, in either text-encoded or binary
  form, without altering them. A transport that cannot carry raw bytes
  **MUST** use a reversible encoding (e.g. Base64) and restore the
  exact bytes on the far side.
- **A connection lifecycle.** It **MUST** expose, in order: a point at
  which a connecting peer is **admitted** (its credentials presented
  and looked up), a **message loop** over which frames flow in both
  directions, and a **disconnect** signal when the peer leaves. The
  handshake (**HIVEMIND-CRYPTO-1**) and admission
  (**HIVEMIND-POLICY-1**) run within this lifecycle.
- **Per-peer FIFO ordering.** Frames from one peer **MUST** be
  delivered to the node in the order sent, and frames to one peer in
  the order emitted. This is the transport-level guarantee that
  **HIVEMIND-BRIDGE-1 §6** and **HIVEMIND-NODE-1 §5** depend on.
  Ordering across *different* peers is **not** required.
- **Opacity.** The carrier, and any intermediary on the path, **MUST**
  be able to treat a frame as opaque bytes. Delivery **MUST NOT**
  require any party to read the frame.
- **Non-interference.** Binding code **MUST NOT** alter a frame, and
  **MUST NOT** make a delivery decision from its contents. Logging and
  metrics are an exception: a binding **MAY** decode a frame to record
  it, but the record **MUST NOT** change what the binding delivers.
  Confidentiality and integrity come from **HIVEMIND-CRYPTO-1**.

A transport **MAY** add its own transport-level security (e.g. TLS); it
is complementary to, never a replacement for, the session encryption of
**HIVEMIND-CRYPTO-1**, and no binding requires it — a HiveMind mesh
operates fully without TLS. The Noise handshake carries no
offline-attackable verifier on the wire and its transport ciphers
resist replay by an active attacker (**HIVEMIND-CRYPTO-1 §3**), so the
residual exposure an unprotected link leaves is the linkability of the
admission credential (**HIVEMIND-CRYPTO-1 §3.6**): a reader learns
which nodes exist and when they connected, not anything that opens a
session. A deployment weighs that against its threat model; TLS remains
an optional outer wrapper and nothing more.

A node identifies itself to a transport at admission by presenting a
credential (an access key). The transport looks the credential up and,
on success, hands control to the handshake. How the credential is
carried is **binding-specific** (§§3–6).

The access key is a semi-public identifier rather than a secret
(**HIVEMIND-CRYPTO-1 §3.6**): the secret that authenticates a
connection is the one mixed into the handshake, and it never crosses
the wire. A binding that puts the access key in a URL, a topic name,
or a log therefore exposes **which nodes exist and when they
connected**, and nothing that lets a reader open a session. A
deployment that does not want that visible picks a binding that does
not expose it, or rotates keys.

### 2.1 Reconnection

A transport **MUST** treat a reconnection as a new connection. No
session state, no session key, and no handshake result survives a
disconnect. A reconnect runs a fresh Noise handshake
(**HIVEMIND-CRYPTO-1 §3**).

A reconnecting peer **SHOULD** apply bounded exponential backoff
between attempts. It **SHOULD** also apply jitter to the delay, because
many peers that reconnect together after a server restart otherwise
arrive in step.

As non-normative guidance, the reference client starts at a 5 second
delay, doubles the delay after each failed attempt, caps it at 60
seconds, and resets it after a successful open.

### 2.2 Concurrent connections per credential

§2 places the credential lookup at the admission point: "A node
identifies itself to a transport at admission by presenting a
credential (an access key). The transport looks the credential up and,
on success, hands control to the handshake." One credential may hold
any number of live connections at that point, and nothing bounds the
count.

A credential record **MAY** carry a **concurrency limit**: the number
of connections that credential may hold open at one time. The limit
belongs to the credential record, beside the origination permissions
and the allowed-types whitelist the same record carries
(**HIVEMIND-NODE-1 §3.3**, **HIVEMIND-POLICY-1 §4**), so an operator
sets it per client. A record with no limit is unbounded. A limit of
zero refuses every connection for that credential, which is how an
operator suspends a client without deleting its record.

Enforcing the limit is a **per-binding obligation**, not a term of the
§2 contract, because only the binding knows what a live connection is.
A binding that supports the limit **MUST** state, in its own section,
what it counts and how it refuses. Where a binding says nothing, a
record's limit binds nothing on that binding.

**The count is derived, never kept.** A node **MUST** take the count
from the live connection state the binding already holds, and **MUST
NOT** hold a separate counter that an admit increments and a disconnect
decrements. A derived count needs no release path: a connection that
ends by a close, by a sweep, or by a session expiry leaves the state,
and the count falls with it. A kept counter needs a disconnect signal
that not every binding sends, and a half-open connection then locks a
client out of its own limit.

A binding whose per-peer state is keyed on the credential alone holds
**at most one** live connection for that credential, whatever number of
peers present it. Such a binding **MUST** honour a limit of zero and a
limit of one. A higher limit asks it for nothing, and it **MUST NOT**
report conformance to a higher limit it cannot count.

**The refusal.** The refusal happens before the admission chain, so it
is **not** a chain denial and does not take the wire shape of
**HIVEMIND-POLICY-1 §6**. The node closes the connection and **SHOULD**
log the credential and the count. The refusal is **retryable**: the
credential is valid, the peer is over its limit now and may not be
later, and a refused peer reconnects under the backoff of §2.1. A
credential refusal is the opposite, and a peer that cannot tell the two
apart retries a rejected key forever. The signals therefore **MUST**
differ:

- The refusal **MUST** carry the stable machine-readable reason string
  `connection_limit`. A peer branches on that string, not on prose.
- The WebSocket binding (§3) closes with code **1013** (Try Again
  Later). It **MUST NOT** use 1008, which that binding already sends
  for an invalid credential and for a malformed message.
- The HTTP binding (§4) answers the session-open request with status
  **429**. It **MUST NOT** use 403, which is the answer to a credential
  that is refused outright.
- Any other binding **MUST** name its own refusal signal, and that
  signal **MUST** be distinct from the one it gives for a refused
  credential.

**Established connections stay.** A node **MUST NOT** close an
established connection to make room for a new one. A connection that
fails a liveness check is not established. The holder of a
credential could then evict the node that is using it, one connect at a
time, and the loss falls on a satellite that is doing nothing wrong.
Refusing the new connection puts the loss on the party that exceeded
the limit.

---

## 3. WebSocket binding (reference)

The WebSocket binding is the **reference transport** and the one every
general-purpose implementation **SHOULD** support.

- It is a **persistent, bidirectional** connection: once open, either
  side sends a frame at any time, and ordering is the socket's native
  FIFO.
- The connecting peer presents its credential at connection open: it
  connects to
  `ws(s)://host:port` with a URL query parameter **`authorization`**
  whose value is `base64(useragent + ":" + access_key)`. No headers or
  first-message authentication are used. On success the node admits
  the peer and the handshake begins.

  A query string is recorded wherever URLs are recorded — proxy,
  gateway, and server access logs. The access key in it is an
  identifier, not a key (§2), so what those records expose is **which
  node connected and when**, not a way to open a session. A deployment
  that does not want that record kept uses `wss://`, a trusted overlay
  network, or a binding that carries the identifier elsewhere. None of
  these is required for conformance.
- A HiveMessage frame maps to **one** WebSocket message: a text message
  for a text-encoded frame (**HIVEMIND-WIRE-1 §3**), a binary message
  for a binary frame (**HIVEMIND-WIRE-1 §4**).
- The **RECOMMENDED** default port is **5678**.
- Closing the socket is the disconnect signal.
- It counts, for the concurrency limit of §2.2, the open sockets whose
  credential lookup succeeded. It refuses a connection over the limit
  with close code **1013** and the reason `connection_limit`.
- An implementation **SHOULD** use WebSocket ping and pong to detect a
  dead link, and **SHOULD** treat a pong that does not arrive within
  the timeout as a disconnect. Reference defaults are a 25 to 30 second
  ping interval and a 10 to 20 second pong timeout. A client's ping
  interval **SHOULD NOT** exceed the server's, because the server then
  drops the client first.

Its persistent, low-latency nature makes it the only binding in this
spec **RECOMMENDED** for real-time audio streaming
(**HIVEMIND-AUDIO-1**).

---

## 4. HTTP polling binding

The HTTP binding serves environments where a persistent socket is
unavailable (restrictive proxies, simple clients). It trades latency
for reach.

- It is **stateful on the node side and polled by the peer**: the node
  maintains a per-peer outbound queue; the peer **pulls** messages
  rather than receiving a push.
- The peer **MUST** open a session before sending or polling, and close
  it when done; these correspond to the admit and disconnect points of
  §2.
- The peer presents its credential on **every request**, session open
  included, as a URL query parameter **`authorization`** whose value is
  `base64(useragent + ":" + access_key)`, the same value the WebSocket
  binding carries (§3). No header or body field carries it.

  As in §3, a query string is recorded wherever URLs are recorded. The
  access key in it is an identifier, not a key (§2), so those records
  expose which node connected and when. A deployment that does not
  want that record kept uses `https://` or a trusted overlay network.
  Neither is required for conformance.
- The peer **sends** a frame by submitting it; the node **enqueues**
  outbound frames and the peer **retrieves** them by polling. Text and
  binary frames are retrieved over distinct retrieval paths, binary
  frames reversibly encoded for transit (§2).
- Because there is no server push, the node **MUST** retain a peer's
  outbound frames until the peer polls them, until the session closes,
  or until an implementation-defined retention bound elapses. An
  unbounded obligation exhausts storage on a publicly reachable node. The
  implementation **MUST** document the bound, and the bound **SHOULD**
  be at least an order of magnitude above the expected poll interval.
  The peer **SHOULD** poll often enough to bound response latency.
- It keys its per-peer state on the credential, so it holds at most one
  live session per credential (§2.2). It honours a limit of zero and a
  limit of one, refusing the session-open request with status **429**
  and the reason `connection_limit`, and it claims no higher limit. The
  count is the live session, so an expiry releases it with no
  disconnect signal.
- The **RECOMMENDED** default port is **5679**.

Per-peer FIFO is provided by the per-peer queue. The binding is
appropriate for command/response interactions; it is **not**
appropriate for real-time audio.

---

## 5. MQTT binding

> **Status: Provisional.** This binding is specified ahead of a
> reference implementation. Its requirements are expected to tighten
> once one exists; conformance against it is provisional until then.

The MQTT binding carries frames through a broker, fitting deployments
that already run one (home automation, IoT deployments).

- Frames travel on a **topic scheme** that separates directions and
  status, namespaced per server and per satellite. A binding **MUST**
  define a topic scheme comprising a client-to-server topic, a
  server-to-client topic, and a retained status topic per satellite.
- A binding **MUST** carry control frames with an at-least-once
  delivery guarantee (QoS 1) and **MAY** carry loss-tolerant audio
  frames (**HIVEMIND-AUDIO-1**) with at-most-once delivery (QoS 0) for
  latency. Per-topic ordering gives the required per-peer FIFO (§2).
- Disconnect detection **MUST** use the broker's **last-will**
  mechanism: each satellite registers a retained last-will on its
  status topic so the server learns of an ungraceful drop.
- Broker-level authentication, if present, is **additional** to — never
  a substitute for — the HiveMind handshake (**HIVEMIND-CRYPTO-1**),
  which still runs in-payload. The broker **MUST** only ever see
  ciphertext (§2 opacity).
- A binding **MAY** obscure satellite identifiers in topic names where
  the broker is not trusted with metadata. A topic segment that names
  the satellite is visible to the broker, to its access-control
  configuration, and to its logs.

---

## 6. Usenet binding

> **Status: Provisional (experimental).** A niche, high-latency carrier;
> its requirements are provisional and may be refined as it is exercised.

The Usenet binding is a **high-latency, store-and-forward** carrier for
anonymous, censorship-resistant, or last-resort control links — useful
when peers cannot reach each other directly. It is **not** suitable for
audio.

- Frames are posted as articles to a shared newsgroup and retrieved by
  polling; delivery is measured in poll intervals, not milliseconds.
- Peers address each other with a **hashed-subject** (hSub) scheme
  derived from a shared per-peer secret, so an article's intended reader
  is identifiable without naming the peer in the clear.
- Because the carrier is a public store, an article that carries a
  HiveMessage frame **MUST** be end-to-end encrypted to the peer
  independently of the session layer. The transport's opacity in §2 is
  here a hard requirement, not a courtesy. This binding **MAY** provide
  that encryption at the carrier, encrypting each chunk to the peer's
  public key, and carrying **HIVEMIND-CRYPTO-1** session frames on top
  unchanged. The clause binds frame carriage only. Another application
  that shares the newsgroup and posts no HiveMessage frame is outside
  this binding.
- A payload larger than one article **MUST** be chunked and reassembled:
  each chunk carries a logical-message id, a zero-based sequence index,
  and the total chunk count, and a receiver reassembles in sequence
  order and suppresses duplicates on retrieval.
- Per-peer FIFO follows logical-message order.

---

## 7. Conformance

### A transport binding **MUST**:

- carry **HIVEMIND-WIRE-1** frame bytes unaltered, encoding reversibly
  if it cannot carry raw bytes (§2);
- expose the admit → message-loop → disconnect lifecycle within which
  the handshake and admission run (§2);
- preserve per-peer FIFO ordering in both directions (§2);
- let the carrier and any intermediary treat a frame as opaque bytes
  (§2);
- leave frames unaltered and make no delivery decision from their
  contents, with logging and metrics excepted (§2);
- treat a reconnection as a new connection, with no session state or
  session key carried over (§2.1);
- state, where it supports the concurrency limit of §2.2, what it
  counts and how it refuses, and derive the count from live connection
  state rather than a kept counter (§2.2);
- refuse a connection over the limit at the admission point, keep the
  open ones, and carry the reason `connection_limit` in a signal
  distinct from the one it gives for a refused credential (§2.2).

### A transport binding **MUST NOT**:

- substitute its own transport security for the session encryption of
  **HIVEMIND-CRYPTO-1** (§2);
- require ordering across different peers as a correctness condition
  (§2);
- close an established connection to admit a new one that exceeds a
  credential's concurrency limit (§2.2);
- report conformance to a concurrency limit above the number of live
  connections it can distinguish (§2.2).

### Per-binding:

- WebSocket **SHOULD** be supported by general-purpose implementations
  and is the only binding here **RECOMMENDED** for real-time audio (§3).
- WebSocket **MUST** refuse a connection over the limit with close code
  1013, never 1008 (§2.2, §3).
- HTTP **MUST** retain unpolled outbound frames until retrieved, until
  the session closes, or until a documented retention bound elapses
  (§4), and **MUST** refuse with status 429, never 403 (§2.2, §4).
- MQTT **MUST** carry control frames at QoS 1 and use a retained
  last-will for disconnect detection (§5).
- Usenet **MUST** end-to-end encrypt every article that carries a
  HiveMessage frame and reassemble chunked logical messages in sequence
  order (§6).

---

## See also

- **HIVEMIND-WIRE-1** — the frame bytes a transport carries.
- **HIVEMIND-CRYPTO-1** — the handshake and encryption that run over a
  transport.
- **HIVEMIND-NODE-1** — what a node does with delivered frames.
- **HIVEMIND-AUDIO-1** — why only persistent, low-latency bindings suit
  audio.
