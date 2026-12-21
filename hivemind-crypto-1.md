# Handshake, Identity and Session Encryption Specification

**Spec ID:** HIVEMIND-CRYPTO-1 · **Version:** 1 · **Status:** Draft

This document defines how two HiveMind nodes establish a trusted,
encrypted session: node identity (§2), the connection handshake and
its message sequence (§3) — a single authenticated key agreement built
on the Noise Protocol Framework — the session cipher and its use
(§3.5), and the second, end-to-end encryption layer for peer-addressed
`INTERCOM` messages (§4).

It builds on **HIVEMIND-MSG-1** (the `HANDSHAKE`, `HELLO`, and
`INTERCOM` message types) and **HIVEMIND-WIRE-1** (the framing and
encodings negotiated here). Encryption defined here is applied to the
encoded bytes that **HIVEMIND-WIRE-1** produces.

The key words **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**,
**MAY**, and **RECOMMENDED** are used as in RFC 2119.

---

## 1. Scope

This specification defines:

- **node identity** (§2) — the long-lived identity a node presents;
- the **handshake** (§3) — the ordered Noise exchange that
  authenticates the peers and derives a session key;
- **session encryption** (§3.5) — the Noise transport ciphers and the
  per-message guarantees;
- the **`INTERCOM` end-to-end layer** (§4) — peer-to-peer encryption
  that the nodes in between cannot read.

This specification does **not** define:

- **message framing or encoding** — those are **HIVEMIND-WIRE-1**;
  this spec consumes the negotiated version and encoding;
- **transport-level security** — running the carrier over TLS is a
  deployment choice, complementary to and independent of the session
  encryption here;
- **admission control** — what an authenticated node is permitted to
  do is **HIVEMIND-POLICY-1**; authentication answers *who*, not
  *what*.

---

## 2. Node identity

Every node has a long-lived **identity** comprising:

- a **node identifier** — a human-meaningful name announced to peers;
- an **asymmetric key pair** — a public key, shared with peers, and a
  private key, never transmitted;
- a **static X25519 key pair** — its Noise static key, used by the
  handshake (§3).

A node **MUST** keep its private keys secret and **MUST NOT** transmit
them. The static X25519 key is never sent in the clear: it is exchanged
inside the encrypted portion of the Noise handshake (§3.3), and pinned
on first use (§3.5) so that key pinning survives reconnection.

Public keys travel **in the clear** before any session key exists —
`HELLO` and `HANDSHAKE` messages are exempt from encryption: the
server's public key is sent in its initial unencrypted `HELLO` (§3.3
step 1). The node sends its own public key in the encrypted `HELLO` it
sends after key establishment (§3.3 step 7). This public key is the
basis of the end-to-end layer (§4).

A node **SHOULD** persist its identity — its identifier and both key
pairs — across restarts, so peers can recognize it and so a pinned
static key (§3.5) still matches on reconnection. The Noise static key
**MAY** be distinct from the key pair used by the end-to-end layer
(§4).

Identity establishes *who a node is*. It is independent of any
per-connection session key, which is ephemeral (§3.5).

A node is one application acting as a peer, not the user or the
host that runs it. Each application **MUST** hold an identity of its
own: two applications on one host under one user account are two
nodes, and they **MUST NOT** present the same identifier or the same
static key pair, because pinning (§3.5) and the PSK cache key on the
identity presented and cannot tell them apart. An implementation
that stores identities for its caller **MUST** locate them per
application by default, keyed on a name the application supplies,
and **MUST NOT** default to a location shared by every application
of the same user. Sharing one identity across applications is a
provisioning choice a deployer makes explicitly, never a default.

---

## 3. The handshake

When a node connects to a server, the two exchange a fixed sequence of
`HELLO` and `HANDSHAKE` messages that authenticate the peers and derive
a shared session key. `HELLO` and `HANDSHAKE` are **exempt** from
encryption — they may be sent before any key exists. After the key is
established, all further traffic is encrypted (§3.5).

The key exchange is an authenticated key agreement built on the **Noise
Protocol Framework** (revision 34). The **node is the Noise
initiator**; the server is the responder. It is the single key-exchange
mechanism: a connection that cannot complete the Noise handshake is
rejected, and there is no unencrypted-session fallback and no
alternative key derivation.

The Noise handshake provides, in one exchange:

- **mutual authentication** — each peer proves possession of its
  static X25519 private key, and of the shared secret;
- **forward secrecy** — the session keys derive from an ephemeral
  X25519 Diffie–Hellman, so recorded ciphertext stays confidential
  even if a static key or the shared secret leaks later;
- **password authentication with no passive oracle** — the shared
  secret enters the handshake only as a Noise PSK mixed into the
  handshake state; no verifier of it crosses the wire, and a passive
  observer gets nothing to attack offline. An active initiator that
  knows a valid access key can test password guesses offline against
  message 2 (§3.4);
- **transcript binding** — every handshake message is mixed into the
  Noise handshake hash `h`; any tampering with any handshake byte
  changes `h` on one side and aborts the handshake.

The handshake is **mandatory on every connection**: there is no
cleartext, pre-shared-key, or password alternative and no
protocol-version ladder to negotiate down (**HIVEMIND-WIRE-1 §2**). A
server **MUST** reject a peer that cannot complete the Noise
handshake — for example one that offers no password, from which the PSK
is derived (§3.4) — rather than fall back to any unencrypted or legacy
exchange.

Everything in this section is a property of the HiveMind layer.
Transport-level security (e.g. TLS) remains an optional, complementary
deployment choice (**HIVEMIND-TRANSPORT-1 §2**); nothing in this
section depends on it.

A node **MUST** complete the handshake before exchanging any
application message.

### 3.1 Cipher suites

The Noise DH function, cipher, and hash are fixed as a **suite**. The
registered suites, in the naming of the Noise specification, are:

| Suite | Support |
|---|---|
| `Noise_<pattern>_25519_ChaChaPoly_SHA256` | **MUST** (mandatory to implement) |
| `Noise_<pattern>_25519_AESGCM_SHA256` | **MAY** (optional alternative) |

where `<pattern>` is one of the handshake patterns of §3.2. Every
conformant implementation **MUST** implement
X25519 + ChaCha20-Poly1305 + SHA-256; AES-256-GCM **MAY** be offered
as an alternative cipher and is used only when both peers support it.

Because a Noise handshake's DH, cipher, and hash are fixed before its
first message is processed, the suite is not negotiated message by
message: the **server advertises** its supported patterns and suites,
preference-ordered, in its cleartext parameters (§3.3 step 2), and the
**node selects** one pattern and one suite from those lists and
initializes the handshake with the corresponding Noise protocol name.
The server's advertised lists are bound into the prologue and the
node's selection into the handshake hash (§3.3), so a suite-stripping
or list-tampering attack aborts the handshake.

### 3.2 Handshake patterns

Two handshake patterns are registered. The pattern names, message
tokens, and processing rules are exactly those of the Noise
specification; this document assigns them roles:

- **`Noise_XXpsk2`** — the **general case** and the **default**: every
  implementation **MUST** support it. Neither peer needs prior
  knowledge of the other's static key: the static keys are exchanged
  (encrypted) inside the handshake, and the **per-client password that
  the access key selects occupies the PSK slot** (§3.4), so the exchange is authenticated by
  the password *and* by the static keys, with the ephemeral DH
  supplying forward secrecy. On completion each peer **SHOULD** pin the
  other's static key (§3.5).
- **`Noise_KKpsk0`** — the **reconnection pattern**: used when both
  peers already hold each other's static public keys (provisioned out
  of band or pinned from a prior `XXpsk2` handshake). It authenticates
  both static keys from the first message and mixes the PSK at the
  start, so a reconnection needs no new pairing exchange.
  Implementations **SHOULD** support it.

**Reconnection default.** After a node completes its first `XXpsk2`
handshake with a server and pins the server's static key (§3.5), the
node **SHOULD** select `KKpsk0` with the pinned keys on every later
connection to that server. A server **SHOULD** advertise `KKpsk0` in
step 2 (§3.3) to a node whose static key it has pinned, and **MUST
NOT** advertise it to a node whose static key it has not pinned. The
node selects `XXpsk2` only when one of these conditions applies:

- the node holds no pinned key for the server;
- the pin was reset (§3.5);
- the server does not advertise `KKpsk0`;
- a `KKpsk0` attempt failed before `Split()` and no `XXpsk2`
  handshake has completed since that failure (the retry rule below).

A node **MAY** retry with `XXpsk2` after a `KKpsk0` attempt that fails
before `Split()`, because the server can hold no pin for the node while
the node holds one for the server. A node that retries **MUST** keep
selecting `XXpsk2` on later connections until an `XXpsk2` handshake
completes. A failed `XXpsk2` attempt does not make `KKpsk0` available
again. Every `XXpsk2` attempt **MUST** enforce the pinned server key
(§3.5). A failed `KKpsk0` attempt **MUST NOT** remove a pin.

A peer whose `XXpsk2` handshake completes against a static key that
**contradicts a pinned key** for that peer identity **MUST** abort the
handshake and reject the connection (§3.5).

### 3.3 Message mapping and prologue

The handshake runs a fixed connection sequence. The `HELLO` and
parameter `HANDSHAKE` at the start are cleartext; the key-exchange
steps carry Noise handshake messages inside `HANDSHAKE` envelopes; the
encrypted `HELLO` becomes the first Noise **transport** message.

1. **Server announces itself** — `HELLO`, unencrypted, sent
   immediately on connect: the server sends its public key (`pubkey`),
   peer identifier (`peer`), and node identifier (`node_id`).
2. **Server states connection parameters** — `HANDSHAKE`, unencrypted:
   the server advertises its supported Noise **patterns** and
   **suites** (preference-ordered, §3.1), the `encodings` it offers and
   whether it supports binary framing (`binarize`;
   **HIVEMIND-WIRE-1 §2–§3**). This step also carries
   `max_protocol_version`, a capability hint a version-aware node reads
   to decide whether the peer supports the Noise handshake at all; it
   is not a version to negotiate down to, and a node that cannot
   complete the handshake described in this section is rejected
   regardless of that value (**HIVEMIND-WIRE-1 §2**).
3. **Node sends Noise message 1** — `HANDSHAKE`: the envelope names,
   in the clear, the node's **selected** pattern and suite (one of
   each, from the server's advertised lists — the Noise protocol name
   is thereby fixed) and carries the Noise message bytes.
   - `XXpsk2` message 1: tokens `e` — the node's ephemeral public key.
     The Noise payload (cleartext at this point, but mixed into `h`)
     carries the node's preference-ordered `encodings` and its
     `binarize` capability.
   - `KKpsk0` message 1: tokens `psk, e, es, ss` — the payload is
     already encrypted; same payload contents.
4. **Server sends Noise message 2** — `HANDSHAKE`:
   - `XXpsk2` message 2: tokens `e, ee, s, es, psk` — the server's
     ephemeral key, the DH mixes, its static key (encrypted), and the
     PSK mix. The (encrypted) Noise payload carries the server's
     selected `encoding`, chosen from the node's list.
   - `KKpsk0` message 2: tokens `e, ee, se` — completes the handshake;
     the encrypted payload carries the same selection. **No step 5
     follows** for `KKpsk0`.
5. **Node sends Noise message 3** (`XXpsk2` only) — `HANDSHAKE`:
   tokens `s, se` — the node's static key (encrypted) and the final DH
   mix. The encrypted payload **MAY** be empty.
6. **`Split()`** — both peers derive the two transport `CipherState`s
   (§3.5). The handshake hash `h` is retained for channel binding.
7. **Node sends session data** — `HELLO`, as the **first Noise
   transport message**: session data (`session`), site identifier
   (`site_id`), its public key (`pubkey`) for the end-to-end layer
   (§4). The session identifier inside `session` is the one the peer
   chose for itself (**HIVEMIND-BRIDGE-1 §4**).
8. **Server confirms the session** — `HELLO`, as the server's **first
   Noise transport message**: the **same payload as step 1**, the
   server's `pubkey`, `peer` identifier and `node_id`. The frame
   carries no new field, and no field fewer. Its value is that it
   decrypts. See the wait rule below.

**The wait rule.** In `XXpsk2` the node sends the last handshake
message (step 5), so `Split()` on the node proves only that the node
finished. The server processes step 5 after that. An authentication failure
there is fatal on the server alone, and it can be a failed AEAD
decryption of the node's static key or a pinned-key contradiction
(§3.2). A node that treats its own `Split()` as admission
therefore reports a session that the server has already rejected, and
the person at that node sees a connected satellite that is not
connected.

Step 8 closes that gap. A node **MUST NOT** present a session, report
itself connected, or send any message other than step 7 until it
decrypts the server's step-8 `HELLO` under its receive `CipherState`.
A node **MUST** treat the close of the connection before step 8, and
the expiry of a bounded wait for step 8, as a failed handshake, and
**MUST** report the failure where it would have reported the session.
The wait bound is an implementation choice. An unbounded wait leaves
the node in the state this rule exists to remove. On a binding with no
server push (**HIVEMIND-TRANSPORT-1 §4**) the node cannot tell a server
that has not sent step 8 from a poll that found an empty queue, so the
bound on such a binding **MUST** be counted in poll attempts, never in
elapsed time. A bound in seconds there fails handshakes on poll latency
alone.

**Step 8 is a confirmation, never an introduction.** A node **MUST NOT**
take identity from a `HELLO` it receives after `Split()`: it **MUST**
keep the server public key, peer identifier and node identifier it
learned at step 1, and **MUST** abort the connection when step 8
contradicts them. A node that announces no node identifier leaves a
pre-spec client unable to tell step 8 from step 1, and the step-8 frame
then overwrites the pinned server key the `INTERCOM` layer of §4
verifies against. The repeated payload of step 8 and this rule each
close that hole, and a conformant node needs both, because the payload
rule binds the server and this rule binds the node.

The server **MUST** send step 8 on every completed handshake, under
both patterns. Under `KKpsk0` the server sends the last handshake
message and the node already holds that proof, so step 8 there
confirms the transport keys and nothing more. One sequence for both
patterns keeps the node's rule free of a per-pattern branch.

**Prologue (downgrade protection).** Both peers **MUST** initialize the
Noise handshake with a **prologue** consisting of, in order: the
envelope payload of the server's cleartext `HELLO` (step 1), the
envelope payload of its cleartext parameter `HANDSHAKE` (step 2), and
the node's selected Noise protocol name (step 3) as a UTF-8 string.
Each payload enters the prologue as its **canonical JSON**: the parsed
payload object serialized with keys sorted, the separators `","` and
`":"` with no whitespace, non-ASCII characters written as-is (not
`\u` escapes), and the result encoded as UTF-8. The prologue does not
use the received envelope bytes, because the seven text encodings
(**HIVEMIND-WIRE-1 §3**) re-encode one payload into different bytes. The
prologue binds the offered
pattern/suite/`encodings` lists, every other advertised parameter, and
the node's cleartext selection into the handshake. The node's
`encodings` list and the server's selection travel in Noise payloads
and are bound by the handshake hash automatically. Any tampering with
the negotiation — stripping a suite, lowering a version bound, editing
a list, rewriting the selection — therefore changes the prologue or
the transcript on exactly one side, and the handshake **MUST** abort
with an authentication failure.

An authentication failure at any Noise step — a failed DH, a failed
AEAD decryption inside the handshake, a PSK mismatch, a pinned-key
contradiction — is **fatal**: the handshake terminates and the
connection is rejected. A wrong password fails **cryptographically at
handshake time**, not as a decrypt error on the first application
frame.

### 3.4 The PSK

The Noise PSK slot carries the **per-client password that the access
key selects**: the server finds the client record by its access key
and uses the password stored for that client. No passive observer
gets an artifact to attack offline. The end of this section states
the limit for an active initiator.

- The PSK **MUST** be 32 bytes.
- When the shared secret is already 32 bytes of full-entropy key
  material (a provisioned key), it is used directly.
- Otherwise the PSK is derived from the password:
  `PSK = KDF(password, salt)` where `salt = SHA-256(node_id)` of the
  server's node identifier announced in step 1, and `KDF` is
  **argon2id** (**RECOMMENDED**) or **PBKDF2-HMAC-SHA256** with at
  least 100 000 iterations (**MAY**), output length 32 bytes. Both
  peers **MUST** derive the PSK identically; the parameters in use are
  advertised in the server's step-2 parameters and thus
  prologue-bound.

A node's PSK source is a **provisioning choice, negotiated by
capability**, and does not change what appears on the wire:

- A **capable** node (a server, or a client that can run argon2id)
  derives the PSK from the password at connect time.
- A **constrained** node (a microcontroller — argon2id's memory cost is
  infeasible there) is **provisioned with the 32-byte PSK directly**,
  computed once on a capable host as `argon2id(password, SHA-256(node_id))`
  for the server it will connect to. Because the value is identical to
  what the server derives, the two interoperate with no server-side
  distinction. A constrained node **MUST NOT** be assumed to derive the
  PSK on-device.
- Equivalently, a constrained node **MAY** be provisioned with a static
  key pair and use the **`KKpsk0`** pattern (§3.2), avoiding on-device
  DH-key generation as well.

The salt (`SHA-256(node_id)`) fixes the PSK to a specific server, so a
provisioned PSK is server-specific — the same property a
password-deriving peer gets automatically.

Because the PSK only *authenticates* the handshake — the session keys
come from the ephemeral DH — compromise of the password does **not**
decrypt recorded sessions, and observation of any number of handshakes
yields no verifier to attack.

**Offline guess by an active initiator.** Under `XXpsk2`, message 2 is
`e, ee, s, es, psk`. An initiator that knows a valid access key sends
message 1 with its own ephemeral key, so it can compute `ee` and `es`.
Message 2 then gives it an AEAD tag that it can test against each
password guess offline, at the cost of one argon2id derivation per
guess. A passive observer cannot make this test. To limit the attack:

- A password **MUST** have enough entropy to resist offline guessing
  at the argon2id cost of this section. A generated password **MUST**
  have at least 64 bits of entropy.
- A server **MUST** rate-limit failed handshakes per access key and
  per source IP address. When a limit applies, the server **MUST**
  refuse the handshake before it sends message 2.

### 3.5 Session encryption, replay resistance, and pinning

After `Split()`, the two Noise transport `CipherState`s — one per
direction — encrypt **all** subsequent traffic:

- Every post-handshake message **MUST** be sent as a Noise transport
  message under the appropriate direction's `CipherState`.
- The AEAD nonce is the `CipherState`'s **monotonically increasing
  64-bit counter**, as the Noise specification defines. Nonces are
  implicit — never transmitted — and never random.
- Because the nonce is strictly sequential, a replayed, reordered, or
  rewound message fails AEAD authentication. A receiver **MUST**
  reject (and **MUST NOT** retry under any other nonce) any transport
  message that fails to decrypt at the current receive counter. This
  gives the session **inherent replay resistance and ordering
  enforcement**. The transport's per-peer FIFO guarantee
  (**HIVEMIND-TRANSPORT-1 §2**) supplies the in-order delivery this
  depends on.
- A sender **MUST NOT** let a `CipherState` nonce reach the Noise
  reserved maximum (2⁶⁴ − 1); before exhaustion it **MUST** either
  invoke the Noise `Rekey()` function (both peers rekeying the
  direction in lockstep) or close and re-establish the connection.
- A single Noise transport message carries at most **65535 bytes**
  (the Noise message-length limit), of which the AEAD tag consumes 16.
  A serialized message larger than what one transport message can hold
  is **segmented** across several consecutive transport messages and
  reassembled by the receiver; the segment framing and reassembly rules
  are defined in **HIVEMIND-WIRE-1 §7**. Because nonces are strictly
  sequential, a sender **MUST** place all segments of one message on
  the wire contiguously and in order for that direction — it **MUST
  NOT** interleave the segments of two messages — and a receiver
  reassembles in nonce order.
- The session is **always encrypted**: `crypto_required` is implicitly
  true. Before `Split()`, a peer **MUST** accept only `HELLO` and
  `HANDSHAKE` messages; after `Split()`, a peer **MUST** reject any
  message that is not a valid Noise transport message. There is no
  cleartext session.

The AEAD tag provides integrity: a receiver **MUST** reject any message
whose authentication tag does not verify.

**Key pinning (TOFU-then-pin).** On the first completed `XXpsk2`
handshake with a peer, each side **SHOULD** persist the peer's static
public key against the peer's identity. A static public key provisioned
out of band for a peer identity (§3.4) counts as a pinned key for that
identity, with the same enforcement and reset rules as a key pinned
after a first `XXpsk2` handshake. On every subsequent handshake with
that identity, the presented static key **MUST** match the pinned key.
A mismatch is a fatal authentication failure. Pinned keys are what make
the `KKpsk0` pattern available on reconnection (§3.2).

**Pin reset.** A pin reset removes the pinned key for one peer
identity. Only a user or an operator action resets a pin, for example
after a peer is reinstalled or moved to new hardware. A node **MUST
NOT** reset a pin by itself, on a failed handshake or for any other
reason. After a reset, the next handshake with that peer is a first
`XXpsk2` handshake, and it pins the key that the peer presents.

The session keys are **ephemeral**: they live only for the duration of
the connection, and a reconnection runs a fresh handshake.

### 3.6 Admission credential

The access key is the admission credential the transport looks up
before the handshake begins (**HIVEMIND-TRANSPORT-1 §2**). The
credential is carried by the transport binding, and the Noise handshake
protects the session that follows it, not the lookup that precedes it.

The access key is a **semi-public identifier**, closer to a username
than to a password. The secret that authenticates the connection is
the shared secret mixed into the handshake as the PSK (§3.4), and no
verifier of it crosses the wire (§3). A binding that records the access
key in a URL, a topic name, or a log therefore discloses an identifier,
not a key, and a node that presents an access key without the matching
secret does not get a session.

The named exposure is **linkability**: whoever reads those artifacts
learns which nodes exist and which one connected when. A deployment
that does not want that visible chooses a binding that does not expose
it, or rotates keys.

> A later revision **MAY** move credential presentation inside
> the encrypted channel — the node would place the access key in its
> encrypted `HELLO` (§3.3 step 7) and the transport would carry a
> non-secret routing identifier only. Nothing implements this, and it
> is stated here as a direction, not a requirement.

Admission — what the credential permits — remains
**HIVEMIND-POLICY-1**'s concern.

---

## 4. The `INTERCOM` end-to-end layer

`INTERCOM` messages (**HIVEMIND-MSG-1 §3**) carry traffic addressed to
a specific peer that **intermediate nodes must not be able to
read**. They add a second encryption layer on top of the per-hop
session encryption of §3.5.

- An `INTERCOM` payload **MUST** be signed by the originating peer and
  encrypted to the **target peer's public key** (§2), so that only the
  named target can decrypt it.
- The target peer **MUST** verify the origin signature against a
  **pinned public key** for the originator, and **MUST** reject a
  message whose signature does not verify.
- Verification is **fail-closed**. A target that holds no pinned key
  for the originator, or receives a message carrying no signature,
  **cannot** authenticate the origin and **MUST** reject the message —
  it **MUST NOT** decrypt or dispatch it as unauthenticated traffic.
  Authenticity is not an optional upgrade on this layer: a target that
  fell back to processing unverifiable messages would let any sender
  bypass the requirement above by simply presenting no key.
- The trust anchor is established by **trust on first use**: a peer's
  public key, as presented in its `HELLO` (**HIVEMIND-MSG-1 §3**), is
  pinned the first time it is seen for a given access credential, and a
  later `HELLO` **MUST NOT** move an existing pin. Implementations
  **MUST** document that the first presenter of a credential therefore
  owns its pin — a `HELLO` asserts a key, it does not prove possession
  of the matching private key — so a leaked credential is a pin-seizure
  risk until an out-of-band anchor is available.
- Every form an `INTERCOM` payload may take **MUST** be authenticated
  the same way. Where an implementation also accepts an `INTERCOM`
  whose payload is a plaintext or already-decoded envelope rather than
  a signed ciphertext, those forms carry no origin proof at all and a
  node **MUST** refuse them. A signature check that guards only the
  encrypted form is trivially evaded by sending the unencrypted one.
- A node forwarding an `INTERCOM` message **MUST** treat the
  payload as opaque: it routes by the envelope metadata
  (**HIVEMIND-MSG-1 §5**) and **MUST NOT** attempt to decrypt or
  rewrite the payload.
- A rejected `INTERCOM` **MUST** be dropped, not relayed onward
  (**HIVEMIND-MSG-1 §5**).

This layer makes peer-to-peer confidentiality independent of the trust
placed in any node along the path.

This layer's key agreement is independent of the connection handshake
(§3). It does not have the forward secrecy of the connection layer
(§3.5), because it derives no ephemeral keys. Moving it onto the Noise
framework, for example a peer-to-peer `KK` exchange over the pinned
static keys (§3.2, §3.5), would close that difference. No revision
specifies it and nothing implements it.

---

## 5. Conformance

### A node **MUST**:

- hold a long-lived identity and keep its private keys secret (§2);
- complete the Noise handshake (§3) before any application message;
- implement the `Noise_XXpsk2` pattern with the
  `25519_ChaChaPoly_SHA256` suite (§3.1–§3.2);
- initialize the handshake prologue with the canonical JSON of the
  server's cleartext `HELLO` and parameter `HANDSHAKE` payloads, then
  the selected Noise protocol name, and abort on any prologue or
  transcript mismatch (§3.3);
- use a 32-byte PSK, derived from a password with argon2id or
  PBKDF2-HMAC-SHA256 when the secret is not full-entropy key material
  (§3.4);
- treat authentication failure as a fatal, connection-rejecting error
  (§3.3);
- run the mandatory Noise handshake on every connection and reject any
  peer that cannot complete it, with no cleartext or legacy fallback
  (§3);
- encrypt all post-handshake traffic with the Noise transport
  `CipherState`s (§3.5);
- reject any post-`Split()` message that is not a valid Noise transport
  message at the current receive counter, never retrying under another
  nonce, and reject any message whose AEAD tag fails to verify (§3.5);
- send, as a server, the step-8 confirming `HELLO`, carrying the step-1
  payload including `pubkey`, on every completed handshake (§3.3);
- wait, as a connecting node, for the step-8 `HELLO` to decrypt before
  it presents a session or sends any further message, and report a
  failed handshake when the connection closes or the bounded wait
  expires first, the bound counted in poll attempts on a polled binding
  (§3.3);
- rekey or reconnect before a `CipherState` nonce is exhausted (§3.5);
- renegotiate a fresh session on every reconnection (§3.5);
- after a failed `KKpsk0` attempt, when retrying with `XXpsk2`, keep
  selecting `XXpsk2` on later connections until an `XXpsk2` handshake
  completes, and enforce the pinned server key on every attempt (§3.2);
- treat a static public key provisioned out of band (§3.4) as a pinned
  key, and enforce the pinned static key on every handshake with a
  pinned peer identity (§3.5);
- never advertise `KKpsk0`, as a server, to a node whose static key
  it has not pinned (§3.2);
- keep `INTERCOM` payloads opaque when relaying, and — when they are
  the target — verify the origin signature against a pinned key,
  rejecting the message when the signature fails, when no signature is
  present, or when no pinned key exists for the originator (§4);
- drop a rejected `INTERCOM` rather than relaying it onward (§4,
  **HIVEMIND-MSG-1 §5**).

### A node **MUST NOT**:

- transmit a private key (§2);
- accept an unencrypted message after `Split()` (§3.5);
- treat its own `Split()` as proof that the server admitted the
  connection (§3.3);
- take identity from a `HELLO` received after `Split()`, or keep a
  connection whose step 8 contradicts step 1 (§3.3);
- decrypt or rewrite an `INTERCOM` payload it is merely relaying (§4);
- reset a pin by itself, without a user or operator action (§3.5).

### A node **SHOULD**:

- select `KKpsk0` with the pinned keys on every connection to a server
  whose static key it has pinned, when the server advertises it (§3.2);
- advertise `KKpsk0`, as a server, to every node whose static key it
  has pinned (§3.2).

---

## See also

- **HIVEMIND-MSG-1** — the `HANDSHAKE`, `HELLO`, and `INTERCOM` message
  types.
- **HIVEMIND-WIRE-1** — the framing and encodings negotiated
  in the handshake.
- **HIVEMIND-NODE-1** — how `INTERCOM` and other types are routed
  across the mesh.
- **HIVEMIND-POLICY-1** — what an authenticated node is permitted to
  do.
- **HIVEMIND-TRANSPORT-1** — the carrier the handshake runs over.
