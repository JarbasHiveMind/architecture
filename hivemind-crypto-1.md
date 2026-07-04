# Handshake, Identity and Session Encryption Specification

**Spec ID:** HIVEMIND-CRYPTO-1 · **Version:** 3 · **Status:** Draft

This document defines how two HiveMind nodes establish a trusted,
encrypted session: node identity (§2), the connection handshake and
its message sequence (§3), the session cipher and its use (§4), and
the second, end-to-end encryption layer for peer-addressed `INTERCOM`
messages (§5).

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
  peers and derives a session key;
- **session encryption** (§4) — the symmetric cipher and the
  per-message guarantees;
- the **`INTERCOM` end-to-end layer** (§5) — peer-to-peer encryption
  that relays cannot read.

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

Identity establishes *who a node is*. It is independent of any
per-connection session key, which is ephemeral (§4).

---

## 3. The handshake

When a node connects to a server, the two exchange a fixed sequence of
`HELLO` and `HANDSHAKE` messages that authenticate the peers and
derive a shared session key. `HELLO` and `HANDSHAKE` are **exempt**
from encryption — they may be sent before any key exists. After the
key is established, all further traffic is encrypted (§4).

### 3.1 Sequence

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
   is established, the node sends its session data (`session`), site
   identifier (`site_id`), and repeats its public key (`pubkey`) for
   the end-to-end layer (§5).

A node **MUST** complete this sequence before exchanging any
application message, unless a key was exchanged out of band (§3.3).

### 3.2 Authentication modes

A handshake authenticates by one of two modes. The **password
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
unencrypted message.

---

## 4. Session encryption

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

A deployment exposed to active attackers **SHOULD** obtain replay
protection from an ordered, replay-protected transport (for example a
trusted overlay network or TLS, **HIVEMIND-TRANSPORT-1 §2**) or from a
future revision of this specification that binds messages to a
sequence. This is a residual exposure of the session layer, not a
transport a HiveMind mesh is required to run over.

---

## 5. The `INTERCOM` end-to-end layer

`INTERCOM` messages (**HIVEMIND-MSG-1 §3**) carry traffic addressed to
a specific peer that **intermediate relay nodes must not be able to
read**. They add a second encryption layer on top of the per-hop
session encryption of §4.

- An `INTERCOM` payload **MUST** be signed by the originating peer and
  encrypted to the **target peer's public key** (§2), so that only the
  named target can decrypt it.
- The target peer **MUST** verify the signature when it holds an
  **established trust anchor** — a pinned public key — for the
  originator. Absent a trust anchor, the signature proves only that
  *some* key holder signed the payload: `INTERCOM` then provides
  confidentiality to the target **without origin authenticity**. How a
  trust anchor is established (pinning, out-of-band exchange, or
  otherwise) is not defined here; a revision of this specification will
  define it.
- A relay node forwarding an `INTERCOM` message **MUST** treat the
  payload as opaque: it routes by the envelope metadata
  (**HIVEMIND-MSG-1 §5**) and **MUST NOT** attempt to decrypt or
  rewrite the payload.
- A target peer that verifies a signature (against a trust anchor as
  above) **MUST** reject a message whose signature does not verify.

This layer makes peer-to-peer confidentiality independent of the trust
placed in any relay along the path.

---

## 6. Conformance

### A node **MUST**:

- hold a long-lived identity and keep its private key secret (§2);
- complete the handshake sequence (§3.1) before any application
  message, unless a key was pre-shared out of band (§3.3);
- use a fresh IV (and thus salt) per password handshake (§3.2);
- run the transport over TLS when using the password handshake across
  an untrusted network (§3.2);
- obtain replay protection from the transport or a sequence-binding
  revision when exposed to active attackers (§4.1);
- treat authentication failure as a fatal, connection-rejecting error
  (§3.2);
- encrypt all post-handshake traffic with the negotiated AEAD cipher
  and a unique IV per message (§4);
- reject any message whose AEAD tag fails to verify (§4);
- renegotiate a fresh session key on every reconnection (§4);
- drop unencrypted post-handshake messages when `crypto_required` was
  advertised (§4);
- keep `INTERCOM` payloads opaque when relaying and verify their
  signature when they are the target and hold a trust anchor for the
  originator (§5).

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
