# Handshake, Identity and Session Encryption Specification

**Spec ID:** HIVEMIND-CRYPTO-1 · **Version:** 1 · **Status:** Draft · protocol-version-3 handshake (§3.4) provisional

This document defines how two HiveMind nodes establish a trusted,
encrypted session: node identity (§2), the connection handshake and
its message sequence (§3) — the legacy handshake of protocol versions
1–2 (§3.1–§3.3) and the Noise handshake of protocol version 3 (§3.4) —
the session cipher and its use (§4), and the second, end-to-end
encryption layer for peer-addressed `INTERCOM` messages (§5).

It builds on **HIVEMIND-MSG-1** (the `HANDSHAKE`, `HELLO`, and
`INTERCOM` message types) and **HIVEMIND-WIRE-1** (the protocol-version
ladder negotiated here). Encryption defined here is applied to the
encoded bytes that **HIVEMIND-WIRE-1** produces.

The key words **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**,
**MAY**, and **RECOMMENDED** are used as in RFC 2119.

---

## 1. Scope

This specification defines:

- **node identity** (§2) — the long-lived identity a node presents;
- the **handshake** (§3) — the ordered exchange that authenticates the
  peers and derives a session key, in both its legacy (§3.1–§3.3) and
  Noise (§3.4) forms;
- **session encryption** (§4) — the symmetric cipher and the
  per-message guarantees;
- the **`INTERCOM` end-to-end layer** (§5) — peer-to-peer encryption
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
  private key, never transmitted.

A node **MUST** keep its private key secret and **MUST NOT** transmit
it. Public keys travel **in the clear** before any session key exists —
`HELLO` and `HANDSHAKE` messages are exempt from encryption: the server's
public key is sent in its initial unencrypted `HELLO` (§3.1), and in
the asymmetric mode (§3.2) the node's public key is sent in the clear
in its handshake reply. The node also repeats its public key in the
encrypted `HELLO` it sends after key establishment (§3.1). The public
key is the basis of the end-to-end layer (§5). A node **SHOULD**
persist its identity across restarts so peers can recognize it.

A node that supports protocol version 3 (§3.4) additionally holds a
**static X25519 key pair** — its Noise static key. This key pair is
part of the node's identity and follows the same rules: the private
key is never transmitted, and the identity **SHOULD** persist across
restarts so that key pinning (§3.4.5) survives reconnection. The
Noise static key **MAY** be distinct from the key pair used by the
end-to-end layer (§5).

Identity establishes *who a node is*. It is independent of any
per-connection session key, which is ephemeral (§4).

---

## 3. The handshake

When a node connects to a server, the two exchange a fixed sequence of
`HELLO` and `HANDSHAKE` messages that authenticate the peers and
derive a shared session key. `HELLO` and `HANDSHAKE` are **exempt**
from encryption — they may be sent before any key exists. After the
key is established, all further traffic is encrypted (§4).

The handshake has **two generations**, selected by the negotiated
protocol version (**HIVEMIND-WIRE-1 §2**):

- **protocol versions 1–2** run the **legacy handshake** of §3.1–§3.3;
- **protocol version 3** runs the **Noise handshake** of §3.4, which
  replaces the legacy key derivation while riding inside the same
  `HELLO`/`HANDSHAKE` message flow.

A pair of peers **MUST** run the handshake generation matching the
highest protocol version both support: two version-3-capable peers
**MUST** run the Noise handshake; a version-3-capable peer connecting
to a peer whose maximum version is 2 or lower falls back to the legacy
handshake. Deployments **SHOULD** prefer protocol version 3 wherever
both peers support it: it adds forward secrecy, replay resistance,
and downgrade protection that the legacy handshake lacks.

### 3.1 Sequence (protocol versions 1–2)

1. **Server announces itself** — `HELLO`, unencrypted, sent immediately
   on connect: the server sends its public key (`pubkey`), peer
   identifier (`peer`), and node identifier (`node_id`).
2. **Server states connection parameters** — `HANDSHAKE`, unencrypted:
   the server advertises whether the handshake is mandatory
   (`handshake`), whether binary framing is supported (`binarize`),
   whether a pre-shared key (`preshared_key`) or a password handshake
   (`password`) is available, whether unencrypted messages will be
   dropped (`crypto_required`), the minimum and maximum protocol
   versions it supports (`min_protocol_version`,
   `max_protocol_version`; **HIVEMIND-WIRE-1 §2**), and the
   `encodings` and `ciphers` it offers (**HIVEMIND-WIRE-1 §3**, §4).

   `min_protocol_version` is a **floor, not an advertisement**. A
   server **MUST** reject a handshake that completes below its
   configured minimum, at the moment the node's handshake reveals the
   version it is actually performing — not merely refuse nodes whose
   *declared* capability falls short. These differ for the node that
   declares support for a version at or above the floor and then
   performs a lower one anyway: a version-3-capable node completing a
   version-2 password handshake against a floor of 3 **MUST** be
   refused. A floor that is only advertised is silently ignored by
   exactly the peer an operator raised it to exclude.
3. **Node initiates key exchange** — `HANDSHAKE`, unencrypted: the node
   replies with its binary-framing capability (`binarize`), its
   **preference-ordered** `encodings` and `ciphers`, and either a
   handshake **envelope** for the server to validate (password mode) or
   its **public key** in the clear (`pubkey`, asymmetric mode).
4. **Server completes key exchange** — `HANDSHAKE`, unencrypted: the server
   validates the node's envelope (or encrypts the session key to the
   node's public key), derives the session key, and returns its own
   `envelope` together with the selected `encoding` and `cipher` — one
   of each, chosen from the node's lists.
5. **Node sends session data** — `HELLO`, **encrypted**: once the key
   is established, the node sends its session data (`session`),
   including the **session identifier it has chosen for itself**, its
   site identifier (`site_id`), and its public key (`pubkey`) for the
   end-to-end layer (§5). The peer names its own session. The server
   accepts that name, subject to the restrictions of
   **HIVEMIND-BRIDGE-1 §4**.

A node **MUST** complete this sequence before exchanging any
application message, unless a key was exchanged out of band (§3.3).

### 3.2 Authentication modes (protocol versions 1–2)

A legacy handshake authenticates by one of two modes. The **password
handshake** is the **baseline**: every conformant implementation
**MUST** support it. The **asymmetric handshake** is **optional and
provisional** — implementations **MAY** support it.

- **Password handshake** (baseline, **MUST** support) — both peers know
  a shared secret. Each side transmits a cleartext **hashed verifier**
  (`IV || SHA256(IV || password)`), and the session key is derived from
  the password using **PBKDF2** (SHA-256, a high iteration count) with a
  salt derived from the cleartext IVs. A fresh IV per handshake **MUST**
  be used so that two sessions sharing the same password derive
  different keys.

  This construction is **not resistant to passive observation**: the
  verifier is a plain salted hash of the password, so an observer of a
  single handshake on an unprotected link can mount an **offline
  dictionary attack** against it. PBKDF2 stretching protects only the
  derived session key, not the verifier. A deployment therefore
  **SHOULD** provision a **high-entropy** shared secret (one not
  vulnerable to dictionary search) whenever the handshake may be
  observed, and **MAY** additionally shield the link (e.g. a trusted
  overlay network or TLS). None of these is required for conformance;
  the exposure is a property of the password mode a deployment accepts
  when it chooses it, and is removed outright by a high-entropy secret.
  Protocol version 3 (§3.4) removes the exposure structurally: the
  shared secret occupies the PSK slot of a Noise handshake and never
  yields a verifier or a password-derived session key to an observer.

  Authentication is **implicit key confirmation**: a peer holding the
  wrong password derives a different session key, and the first
  encrypted frame it sends or receives fails to decrypt. An
  implementation is **RECOMMENDED** to additionally reject a mismatched
  verifier explicitly at handshake time, so a wrong password fails fast
  rather than as a decrypt error on the first frame.
- **Asymmetric (public-key) handshake** (optional, provisional) — the
  server presents its public key; the node verifies the server's authenticity,
  and the symmetric session key is transmitted encrypted under the
  public key. First-time connections **MAY** use implicit trust when no
  prior public key is known; an implementation that offers this mode
  **SHOULD** support out-of-band verification of public keys to resist a
  machine-in-the-middle. Because this mode is not yet fully specified, a
  deployment that requires strong authentication **SHOULD** rely
  on the password handshake.

A node **MUST** treat an authentication failure as fatal: the
handshake terminates and the connection is rejected.

### 3.3 Skipping the handshake

If a symmetric key was exchanged out of band beforehand, the peers
**MAY** skip the handshake and use that pre-shared key directly. A server
that advertised `crypto_required` **MUST** still drop any subsequent
unencrypted message. This shortcut applies to protocol versions 0–2
only: a protocol-version-3 connection always runs the Noise handshake
(§3.4), whatever keys were provisioned out of band — pre-provisioned
keys select the `KK` pattern (§3.4.2), they do not skip the handshake.

### 3.4 The Noise handshake (protocol version 3)

> **Status: Draft.** This handshake generation is implemented on both
> sides of the reference link and exercised by its test suite. One
> requirement in this section has no implementation and is marked
> where it appears (§3.4.6).

At protocol version 3 the key exchange is an authenticated key
agreement built on the **Noise Protocol Framework** (revision 34). It
replaces the legacy verifier-based key derivation of §3.2 while keeping
the message flow of §3.1: the Noise handshake messages ride inside the
same cleartext `HANDSHAKE` envelopes, and the encrypted `HELLO` remains
the first message of the established session.

The Noise handshake provides, in one exchange:

- **mutual authentication** — each peer proves possession of its
  static X25519 private key, and (in the `psk` patterns) of the shared
  secret;
- **forward secrecy** — the session keys derive from an ephemeral
  X25519 Diffie–Hellman, so recorded ciphertext stays confidential
  even if a static key or the shared secret leaks later;
- **password authentication without an offline oracle** — the shared
  secret enters the handshake only as a Noise PSK mixed into the
  handshake state; no verifier of it ever crosses the wire, and a
  passive observer gains nothing to attack offline;
- **transcript binding** — every handshake message is mixed into the
  Noise handshake hash `h`; any tampering with any handshake byte
  changes `h` on one side and aborts the handshake.

Everything in this section is a property of the HiveMind layer.
Transport-level security (e.g. TLS) remains an optional,
complementary deployment choice (**HIVEMIND-TRANSPORT-1 §2**); nothing
in this section depends on it.

#### 3.4.1 Cipher suites

The Noise DH function, cipher, and hash are fixed as a **suite**. The
registered suites, in the naming of the Noise specification, are:

| Suite | Support |
|---|---|
| `Noise_<pattern>_25519_ChaChaPoly_SHA256` | **MUST** (mandatory to implement) |
| `Noise_<pattern>_25519_AESGCM_SHA256` | **MAY** (optional alternative) |

where `<pattern>` is one of the handshake patterns of §3.4.2. Every
conformant version-3 implementation **MUST** implement
X25519 + ChaCha20-Poly1305 + SHA-256; AES-256-GCM **MAY** be offered
as an alternative cipher and is used only when both peers support it.

Because a Noise handshake's DH, cipher, and hash are fixed before its
first message is processed, the suite is not negotiated message by
message: the **server advertises** its supported patterns and suites,
preference-ordered, in its cleartext parameters (§3.4.3 step 2), and
the **node selects** one pattern and one suite from those lists and
initializes the handshake with the corresponding Noise protocol name.
The server's advertised lists are bound into the prologue and the
node's selection into the handshake hash (§3.4.3), so a
suite-stripping or list-tampering attack aborts the handshake.

#### 3.4.2 Handshake patterns

Two handshake patterns are registered. The pattern names, message
tokens, and processing rules are exactly those of the Noise
specification; this document assigns them roles:

- **`Noise_XXpsk2`** — the **general case** and the **default**: every
  version-3 implementation **MUST** support it. Neither peer needs
  prior knowledge of the other's static key: the static keys are
  exchanged (encrypted) inside the handshake, and the **shared site
  password occupies the PSK slot** (§3.4.4), so the exchange is
  authenticated by the password *and* by the static keys, with the
  ephemeral DH supplying forward secrecy. On completion each peer
  **SHOULD** pin the other's static key (§3.4.5).
- **`Noise_KKpsk0`** — the **pre-provisioned variant**: used when both
  peers already hold each other's static public keys (provisioned out
  of band or pinned from a prior `XXpsk2` handshake). It authenticates
  both static keys from the first message and mixes the PSK at the
  start. Implementations **MAY** support it; when both peers hold each
  other's static keys and both offer it, it **SHOULD** be preferred
  over `XXpsk2`.

A peer whose `XXpsk2` handshake completes against a static key that
**contradicts a pinned key** for that peer identity **MUST** abort the
handshake and reject the connection (§3.4.5).

#### 3.4.3 Message mapping and prologue

The Noise handshake reuses the connection sequence of §3.1. Steps 1–2
are unchanged and cleartext; the key-exchange steps carry Noise
handshake messages inside `HANDSHAKE` envelopes; the encrypted `HELLO`
becomes the first Noise **transport** message. The **node is the Noise
initiator**; the server is the responder.

1. **Server announces itself** — `HELLO`, cleartext, as §3.1 step 1.
2. **Server states connection parameters** — `HANDSHAKE`, cleartext,
   as §3.1 step 2, additionally advertising its supported Noise
   **patterns** and **suites** (preference-ordered).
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
   (§3.4.5). The handshake hash `h` is retained for channel binding.
7. **Node sends session data** — `HELLO`, as the **first Noise
   transport message**: session data (`session`), site identifier
   (`site_id`), its public key (`pubkey`) for the end-to-end layer
   (§5). The session identifier inside `session` is the one the peer
   chose for itself (**HIVEMIND-BRIDGE-1 §4**).

**Prologue (downgrade protection).** Both peers **MUST** initialize the
Noise handshake with a **prologue** consisting of, in order: the exact
envelope payload bytes of the server's cleartext `HELLO` (step 1), the
exact envelope payload bytes of its cleartext parameter `HANDSHAKE`
(step 2), and the node's selected Noise protocol name (step 3) as a
UTF-8 string — thereby binding the advertised
`min_protocol_version`/`max_protocol_version`, the offered
pattern/suite/`encodings` lists, every other advertised parameter, and
the node's cleartext selection into the handshake. The node's
`encodings` list and the server's selection travel in Noise payloads
and are bound by the handshake hash automatically. Any tampering with
the negotiation — stripping a suite, lowering a version bound, editing
a list, rewriting the selection — therefore changes the prologue or
the transcript on exactly one side, and the handshake **MUST** abort
with an authentication failure. A forced downgrade to
protocol version 2 is not silent either: a version-3-capable peer that
knows (by configuration or pinning) that its peer is version-3-capable
**SHOULD** refuse a version-2 negotiation.

An authentication failure at any Noise step — a failed DH, a failed
AEAD decryption inside the handshake, a PSK mismatch, a pinned-key
contradiction — is **fatal**: the handshake terminates and the
connection is rejected (§3.2's fatality rule applies unchanged). A
wrong password fails **cryptographically at handshake time**, not as a
decrypt error on the first application frame.

#### 3.4.4 The PSK

The Noise PSK slot carries the **shared site password**, giving the
handshake password authentication with no offline-attackable artifact
on the wire.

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
  key pair and use the **`KKpsk0`** pattern (§3.4.2), avoiding on-device
  DH-key generation as well.

The salt (`SHA-256(node_id)`) fixes the PSK to a specific server, so a
provisioned PSK is server-specific — the same property a
password-deriving peer gets automatically.

Because the PSK only *authenticates* the handshake — the session keys
come from the ephemeral DH — compromise of the password does **not**
decrypt recorded sessions, and observation of any number of handshakes
yields no verifier to attack. A low-entropy password remains
vulnerable only to an **active online** guess, one per connection
attempt; a server **SHOULD** rate-limit failed handshakes.

#### 3.4.5 Session encryption, replay resistance, and pinning

After `Split()`, the two Noise transport `CipherState`s — one per
direction — encrypt **all** subsequent traffic. For a version-3
session this **replaces** the fresh-random-IV AEAD construction of §4:

- Every post-handshake message **MUST** be sent as a Noise transport
  message under the appropriate direction's `CipherState`.
- The AEAD nonce is the `CipherState`'s **monotonically increasing
  64-bit counter**, as the Noise specification defines. Nonces are
  implicit — never transmitted — and never random.
- Because the nonce is strictly sequential, a replayed, reordered, or
  rewound message fails AEAD authentication. A receiver **MUST**
  reject (and **MUST NOT** retry under any other nonce) any transport
  message that fails to decrypt at the current receive counter. This
  gives the version-3 session **inherent replay resistance and
  ordering enforcement**, closing the residual exposure §4.1 documents
  for version-2 sessions. The transport's per-peer FIFO guarantee
  (**HIVEMIND-TRANSPORT-1 §2**) supplies the in-order delivery this
  depends on.
- A sender **MUST NOT** let a `CipherState` nonce reach the Noise
  reserved maximum (2⁶⁴ − 1); before exhaustion it **MUST** either
  invoke the Noise `Rekey()` function (both peers rekeying the
  direction in lockstep) or close and re-establish the connection.
- There is **no cleartext version-3 session**: `crypto_required` is
  implicitly true at protocol version 3. Before `Split()`, a peer
  **MUST** accept only `HELLO` and `HANDSHAKE` messages; after
  `Split()`, a peer **MUST** reject any message that is not a valid
  Noise transport message.

**Key pinning (TOFU-then-pin).** On the first completed `XXpsk2`
handshake with a peer, each side **SHOULD** persist the peer's static
public key against the peer's identity. On every subsequent handshake
with that identity, the presented static key **MUST** match the pinned
key; a mismatch is a fatal authentication failure. Pinned keys are
what make the `KKpsk0` pattern available on reconnection.

The session keys remain **ephemeral** (§4): they live only for the
duration of the connection, and a reconnection runs a fresh handshake.

#### 3.4.6 Admission credential

The access key is the admission credential the transport looks up
before the handshake begins (**HIVEMIND-TRANSPORT-1 §2**). Protocol
version 3 does not change how it is presented: the credential is
carried by the transport binding, as it is at every other version, and
the Noise handshake protects the session that follows it, not the
lookup that precedes it.

The access key is a **semi-public identifier**, closer to a username
than to a password. The secret that authenticates the connection is
the shared secret mixed into the handshake as the PSK (§3.4.4), and no
verifier of it crosses the wire (§3.4). A binding that records the
access key in a URL, a topic name, or a log therefore discloses an
identifier, not a key, and a node that presents an access key without
the matching secret does not get a session.

The named exposure is **linkability**: whoever reads those artifacts
learns which nodes exist and which one connected when. A deployment
that does not want that visible chooses a binding that does not expose
it, or rotates keys.

> A later protocol version **MAY** move credential presentation inside
> the encrypted channel — the node would place the access key in its
> encrypted `HELLO` (§3.4.3 step 7) and the transport would carry a
> non-secret routing identifier only. Nothing implements this, and it
> is stated here as a direction, not a requirement.

Admission — what the credential permits — remains
**HIVEMIND-POLICY-1**'s concern.

---

## 4. Session encryption (protocol versions 0–2)

This section defines the session layer of protocol versions **0–2**.
A protocol-version-3 session is encrypted by the Noise transport
`CipherState`s instead (§3.4.5), which subsume the guarantees here and
add replay resistance and ordering.

After the handshake, both peers hold a shared symmetric **session
key**. All further messages are encrypted with it.

- The session cipher is an **AEAD** cipher negotiated from a
  preference-ordered set; the registered ciphers are
  `CHACHA20-POLY1305` and `AES-GCM` (AES-256-GCM). A node **MUST**
  support at least one and **MUST** select the most-preferred cipher
  both peers support.
- Each message **MUST** use a **fresh, unique initialization vector**
  (12 bytes). Reusing an IV under the same key is a conformance
  failure.
- The AEAD tag provides integrity: a receiver **MUST** reject any
  message whose authentication tag does not verify.

The session key is **ephemeral**: it lives only for the duration of the
connection, and a reconnection **MUST** renegotiate a fresh key. A node
that advertised `crypto_required` **MUST** drop any unencrypted message
received after the handshake.

### 4.1 Replay

The session layer provides **no replay protection of its own**. A
fresh IV and a valid AEAD tag prove that a message was produced by a
key holder; they do not bind the message to its position in the
stream. A captured genuine ciphertext re-injected by an active
attacker will authenticate and decrypt like the original.

This is a residual exposure of the **version-0–2** session layer, not
a transport a HiveMind mesh is required to run over. **Protocol
version 3 closes it in the HiveMind layer**: the Noise transport
nonces bind every message to its position in the stream (§3.4.5). A
deployment exposed to active attackers **SHOULD** negotiate protocol
version 3; where a peer cannot, it **MAY** interpose an ordered,
replay-protected carrier (for example a trusted overlay network or
TLS, **HIVEMIND-TRANSPORT-1 §2**) as defense in depth.

---

## 5. The `INTERCOM` end-to-end layer

`INTERCOM` messages (**HIVEMIND-MSG-1 §3**) carry traffic addressed to
a specific peer that **intermediate nodes must not be able to
read**. They add a second encryption layer on top of the per-hop
session encryption of §4.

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
  node that requires encrypted traffic (§4) **MUST** refuse them. A
  signature check that guards only the encrypted form is trivially
  evaded by sending the unencrypted one.
- A node forwarding an `INTERCOM` message **MUST** treat the
  payload as opaque: it routes by the envelope metadata
  (**HIVEMIND-MSG-1 §5**) and **MUST NOT** attempt to decrypt or
  rewrite the payload.
- A rejected `INTERCOM` **MUST** be dropped, not relayed onward
  (**HIVEMIND-MSG-1 §5**).

This layer makes peer-to-peer confidentiality independent of the trust
placed in any node along the path.

This layer's key agreement is independent of the connection handshake
generation (§3): it applies unchanged at every protocol version. It
does not have the forward secrecy the connection layer gained at
version 3, because it derives no ephemeral keys. Moving it onto the
Noise framework (§3.4), for example a peer-to-peer `KK` exchange over
the pinned static keys, would close that difference. No revision
specifies it and nothing implements it.

---

## 6. Conformance

### A node **MUST**:

- hold a long-lived identity and keep its private key secret (§2);
- complete the handshake sequence of the negotiated protocol version
  (§3.1 or §3.4) before any application message, unless a key was
  pre-shared out of band on a version-0–2 connection (§3.3);
- run the handshake generation matching the highest protocol version
  both peers support (§3);
- use a fresh IV (and thus salt) per legacy password handshake (§3.2);
- treat authentication failure as a fatal, connection-rejecting error
  (§3.2, §3.4.3);
- encrypt all post-handshake traffic with the negotiated AEAD cipher
  and a unique IV per message (§4), or with the Noise transport
  `CipherState`s at protocol version 3 (§3.4.5);
- reject any message whose AEAD tag fails to verify (§4, §3.4.5);
- renegotiate a fresh session key on every reconnection (§4, §3.4.5);
- drop unencrypted post-handshake messages when `crypto_required` was
  advertised (§4) — and always at protocol version 3 (§3.4.5);
- reject a handshake completing below the configured
  `min_protocol_version`, judged on the version actually performed
  (§3.1);
- keep `INTERCOM` payloads opaque when relaying, and — when they are
  the target — verify the origin signature against a pinned key,
  rejecting the message when the signature fails, when no signature is
  present, or when no pinned key exists for the originator (§5);
- drop a rejected `INTERCOM` rather than relaying it onward (§5,
  **HIVEMIND-MSG-1 §5**).

### A version-3 node additionally **MUST**:

- implement the `Noise_XXpsk2` pattern with the
  `25519_ChaChaPoly_SHA256` suite (§3.4.1–§3.4.2);
- initialize the handshake prologue with the exact bytes of the
  server's cleartext `HELLO` and parameter `HANDSHAKE`, and abort on
  any prologue or transcript mismatch (§3.4.3);
- use a 32-byte PSK, derived from a password with argon2id or
  PBKDF2-HMAC-SHA256 when the secret is not full-entropy key material
  (§3.4.4);
- reject any post-`Split()` message that is not a valid Noise transport
  message at the current receive counter, never retrying under another
  nonce (§3.4.5);
- rekey or reconnect before a `CipherState` nonce is exhausted
  (§3.4.5);
- enforce a pinned static key on every handshake with a pinned peer
  identity (§3.4.5);

### A node **MUST NOT**:

- transmit its private key (§2);
- reuse an IV under the same session key (§4);
- decrypt or rewrite an `INTERCOM` payload it is merely relaying (§5).

---

## See also

- **HIVEMIND-MSG-1** — the `HANDSHAKE`, `HELLO`, and `INTERCOM` message
  types.
- **HIVEMIND-WIRE-1** — the protocol-version ladder and encodings
  negotiated in the handshake.
- **HIVEMIND-NODE-1** — how `INTERCOM` and other types are routed
  across the mesh.
- **HIVEMIND-POLICY-1** — what an authenticated node is permitted to
  do.
- **HIVEMIND-TRANSPORT-1** — the carrier the handshake runs over.
