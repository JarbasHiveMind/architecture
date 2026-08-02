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
  opacity;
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
operates fully without TLS. Deployments running protocol versions 0–2
weigh the residual exposures that session layer leaves on an
unprotected link — the credential presented at admission, the
password-handshake verifier (**HIVEMIND-CRYPTO-1 §3.2**), and replay by
an active attacker (**HIVEMIND-CRYPTO-1 §4.1**) — against their threat
model. Protocol version 3 removes those exposures inside the HiveMind
layer (**HIVEMIND-CRYPTO-1 §3.4**); TLS remains, at every version, an
optional outer wrapper and nothing more.

A node identifies itself to a transport at admission by presenting a
credential (an access key). The transport looks the credential up and,
on success, hands control to the handshake. How the credential is
carried is binding-specific (§§3–6) **for protocol versions 0–2 only**.
On a protocol-version-3 connection an implementation **MUST NOT** put
the credential in any cleartext transport artifact. It **MUST** present
the credential inside the Noise channel (**HIVEMIND-CRYPTO-1 §3.4.6**),
and it **MUST** limit the transport to a non-secret routing identifier.

> **Implementation status (2026-08).** No conformant implementation of
> the version-3 credential rule exists. The reference client and the
> reference server still put the access key in the WebSocket URL query
> string on a version-3 connection, and the encrypted-presentation path
> of **HIVEMIND-CRYPTO-1 §3.4.6** is unimplemented. A version-3
> connection is therefore not credential-clean today. The requirement
> above states what an implementation must do, not what one does.

### 2.1 Reconnection

A transport **MUST** treat a reconnection as a new connection. No
session state, no session key, and no handshake result survives a
disconnect. At protocol version 3 a reconnect runs a fresh Noise
handshake (**HIVEMIND-CRYPTO-1 §3.4**).

A reconnecting peer **SHOULD** apply bounded exponential backoff
between attempts. It **SHOULD** also apply jitter to the delay, because
many peers that reconnect together after a server restart otherwise
arrive in step.

As non-normative guidance, the reference client starts at a 5 second
delay, doubles the delay after each failed attempt, caps it at 60
seconds, and resets it after a successful open.

---

## 3. WebSocket binding (reference)

The WebSocket binding is the **reference transport** and the one every
general-purpose implementation **SHOULD** support.

- It is a **persistent, bidirectional** connection: once open, either
  side sends a frame at any time, and ordering is the socket's native
  FIFO.
- On a connection negotiated at protocol version 0–2, the connecting
  peer presents its credential at connection open: it connects to
  `ws(s)://host:port` with a URL query parameter **`authorization`**
  whose value is `base64(useragent + ":" + access_key)`. No headers or
  first-message authentication are used. On success the node admits
  the peer and the handshake begins.

  A credential in a URL query string is exposed wherever URLs are
  recorded — proxy, gateway, and server access logs. TLS hides the
  query string from an observer on the path, but it mitigates the
  interception risk only when the client verifies the server
  certificate. The reference server generates a self-signed
  certificate, and the reference client defaults to `self_signed=True`,
  which sets `cert_reqs=CERT_NONE` and disables hostname checking. That
  link is encrypted and unauthenticated, so an active attacker
  intercepts it and reads the credential. A deployment whose links
  cross networks it does not trust **SHOULD** use `wss://` with
  certificate verification, a trusted overlay network, or
  per-deployment key rotation. None of these is required for
  conformance.
- On a protocol-version-3 connection the URL **MUST NOT** carry the
  access key. It **MAY** carry a non-secret routing identifier (for
  example the `useragent`), and the implementation **MUST** present the
  credential inside the Noise channel after the handshake
  (**HIVEMIND-CRYPTO-1 §3.4.6**). A peer that intends to negotiate
  version 3 connects without the `authorization` query parameter, and a
  server that admits such a connection defers admission to the
  in-channel credential.

  > **Implementation status (2026-08).** Neither reference side does
  > this. The client always appends `?authorization=`, and the server
  > requires that query parameter before it negotiates a version. See
  > the note in §2.
- A HiveMessage frame maps to **one** WebSocket message: a text message
  for a text-encoded frame (**HIVEMIND-WIRE-1 §3**), a binary message
  for a binary frame (**HIVEMIND-WIRE-1 §4**).
- The **RECOMMENDED** default port is **5678**.
- Closing the socket is the disconnect signal.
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
- The peer **sends** a frame by submitting it; the node **enqueues**
  outbound frames and the peer **retrieves** them by polling. Text and
  binary frames are retrieved over distinct retrieval paths, binary
  frames reversibly encoded for transit (§2).
- Because there is no server push, the node **MUST** retain a peer's
  outbound frames until the peer polls them, until the session closes,
  or until an implementation-defined retention bound elapses. An
  unbounded obligation exhausts storage on a public relay. The
  implementation **MUST** document the bound, and the bound **SHOULD**
  be at least an order of magnitude above the expected poll interval.
  The peer **SHOULD** poll often enough to bound response latency.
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
- A binding **MUST NOT** put the admission credential in a topic name
  or in any other routing artifact, because §2 forbids the credential
  in any cleartext transport artifact on a version-3 connection, and a
  topic name is visible to the broker, to its access-control
  configuration, and to every broker log. A binding **SHOULD** derive
  the routing segment from a non-secret per-client identifier.
- A binding **MAY** obscure satellite identifiers in topic names where
  the broker is not trusted with metadata.

> **Implementation status (2026-08).** The shipped MQTT binding uses
> the access key itself as the topic segment, so it does not conform to
> the rule above.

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
  session key carried over (§2.1).

### A transport binding **MUST NOT**:

- substitute its own transport security for the session encryption of
  **HIVEMIND-CRYPTO-1** (§2);
- require ordering across different peers as a correctness condition
  (§2).

### Per-binding:

- WebSocket **SHOULD** be supported by general-purpose implementations
  and is the only binding here **RECOMMENDED** for real-time audio (§3).
- HTTP **MUST** retain unpolled outbound frames until retrieved, until
  the session closes, or until a documented retention bound elapses
  (§4).
- MQTT **MUST** carry control frames at QoS 1, use a retained
  last-will for disconnect detection, and keep the admission credential
  out of topic names (§5).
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
