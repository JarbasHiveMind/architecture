# Wire Encoding and Binary Framing Specification

**Spec ID:** HIVEMIND-WIRE-1 · **Version:** 2 · **Status:** Draft

This document defines how a **HiveMessage** (HIVEMIND-MSG-1) is
serialized for transport: the protocol-version ladder (§2), the
text encodings (§3), the compact binary frame layout (§4), and the
handling tags carried with binary payloads (§5).

It builds on **HIVEMIND-MSG-1** (the envelope) and is consumed by any
transport that carries HiveMessages as byte streams. The choice of
transport — WebSocket, HTTP, MQTT, or other — is out of scope; this
spec fixes the bytes, not the carrier.

The key words **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**,
**MAY**, and **RECOMMENDED** are used as in RFC 2119.

---

## 1. Scope

This specification defines:

- the **protocol versions** (§2) and what each one permits;
- the **text encodings** (§3) a node may negotiate for JSON framing;
- the **binary frame** (§4) — the header bit-layout, the message-type
  encoding, and the payload/metadata blocks;
- the **binary payload tags** (§5) — the handling instruction attached
  to a `BINARY` message;
- **compression** (§6).

This specification does **not** define:

- the **envelope structure or message types** — those are
  **HIVEMIND-MSG-1**;
- **key exchange or cipher** — those are **HIVEMIND-CRYPTO-1**;
  encryption is applied to the encoded bytes this spec produces;
- the **transport** — sockets, ports, and connection lifecycle belong
  to the transport plugin, not to this spec.

---

## 2. Protocol versions

A connection operates at one of three protocol versions, negotiated
during the handshake (**HIVEMIND-CRYPTO-1**). Higher versions are
supersets of lower ones in capability.

| Version | Framing | Key exchange | Compression |
|---|---|---|---|
| **0** | JSON only | Pre-shared key only | None |
| **1** | JSON, with a password handshake | Password handshake | None |
| **2** | JSON **or** binary frames | Password handshake | Optional |

A node **MUST** advertise the highest version it supports and **MUST**
operate at the highest version both peers support. A node **MUST NOT**
send binary frames (§4) on a connection negotiated below version 2.

---

## 3. Text encodings

When a message is framed as text, its JSON serialization is wrapped in
a negotiated **encoding** so that the encrypted bytes survive any
transport. A node **MUST** support at least one encoding and **MUST**
announce the encodings it accepts during the handshake. The registered
encodings are:

| Encoding | Description |
|---|---|
| `JSON-B64` | Base64 |
| `JSON-URLSAFE-B64` | URL-safe Base64 |
| `JSON-B91` | Base91 |
| `JSON-Z85B` | Z85 (binary variant) |
| `JSON-Z85P` | Z85 (printable variant) |
| `JSON-B32` | Base32 |
| `JSON-HEX` | Hexadecimal |

Encodings differ only in transport-safety and density; they carry the
same JSON. A node **MUST NOT** treat the choice of encoding as
security-relevant — confidentiality and integrity come from
**HIVEMIND-CRYPTO-1**, not from the encoding.

---

## 4. Binary frame

At protocol version 2, when both peers negotiate binary framing, a
message **MAY** be sent as a compact binary frame instead of a text
encoding. The frame begins with a bit-packed header, followed by a
metadata block and then the payload block.

### 4.1 Header layout

```
<1=start_marker> <1=versioned_bit> [<8=protocol_version>] <5=msg_type> <1=compression_bit> <8=metadata_len>
```

| Field | Bits | Meaning |
|---|---|---|
| Start marker | 1 | Always `1`; used for bit-alignment. |
| Versioned flag | 1 | `1` if a protocol-version byte follows. |
| Protocol version | 8 | Present only when the versioned flag is `1`. |
| Message type | 5 | The message type, encoded per §4.2 (up to 32 types). |
| Compression flag | 1 | `1` if the payload and metadata are zlib-compressed (§6). |
| Metadata length | 8 | Length, in bytes, of the metadata block. |

After the header come the **metadata bytes**, then the **payload
bytes**. A sender **MUST** zero-pad the trailing bits to a byte
boundary; a receiver **MUST** ignore that padding.

### 4.2 Message-type encoding

In a binary frame the message type is carried as a 5-bit unsigned
integer with the following assignment:

| Value | Type |
|---|---|
| 0 | `HANDSHAKE` |
| 1 | `BUS` |
| 2 | `SHARED_BUS` |
| 3 | `BROADCAST` |
| 4 | `PROPAGATE` |
| 5 | `ESCALATE` |
| 6 | `INTERCOM` |
| 7 | `PING` |
| 8 | *reserved* |
| 9 | `HELLO` |
| 10 | `THIRDPRTY` |
| 11 | *reserved* |
| 12 | `BINARY` |

A receiver **MUST** map the 5-bit value back to its message type and
**MUST** reject a frame carrying an unassigned or reserved value as
malformed. The 5-bit width reserves room for future types without
changing the header layout.

Code **8** is **reserved**: it once carried a distinct `PONG`, which is
not a type in the **HIVEMIND-MSG-1 §3** registry (keepalive uses the
bidirectional `PING`). Code **11** is **reserved** and unassigned. A
sender **MUST NOT** emit either; the codes are retained, not reused, to
keep existing decoders stable.

### 4.3 Types with no binary encoding

The table in §4.2 covers the **payload-bearing, per-link** types. The
**routing and streaming wrapper** types — `QUERY`, `CASCADE`, and
`RENDEZVOUS` (**HIVEMIND-MSG-1 §3**) — have **no binary code** and
**MUST** be sent as text-encoded frames (§3), even on a version-2
connection that uses binary framing for other messages. A version-2
connection therefore mixes binary frames (for `BUS`, `BINARY`, and the
other coded types) with text frames (for the wrapper types) as needed.
A receiver **MUST** accept both forms on the same connection.

This is a deliberate limitation, not an omission: the wrapper types
carry a nested HiveMessage (**HIVEMIND-MSG-1 §4**) rather than a
compact per-link payload, so the binary frame's density buys nothing
for them.

---

## 5. Binary payload tags

A `BINARY` message (type 12) carries opaque bytes. Because the bytes
themselves describe nothing, a **4-bit binary payload tag** immediately
follows the metadata block and tells the receiver how to handle the
content:

| Value | Tag | Handling |
|---|---|---|
| 0 | `UNDEFINED` | Opaque; no handling implied. |
| 1 | `RAW_AUDIO` | A continuous microphone stream. |
| 2 | `NUMPY_IMAGE` | An image as a numeric array (e.g. a camera frame). |
| 3 | `FILE` | A file to be stored; its name travels in metadata. |
| 4 | `STT_AUDIO_TRANSCRIBE` | A complete utterance; transcribe and return the transcript only. |
| 5 | `STT_AUDIO_HANDLE` | A complete utterance; transcribe and act on it. |
| 6 | `TTS_AUDIO` | Synthesized speech to be played back. |

The tag is an **instruction to the receiver**, not a description of the
bytes: the same audio bytes mean "stream me" under `RAW_AUDIO` and
"transcribe and act" under `STT_AUDIO_HANDLE`. A receiver **MUST**
honour the tag and **MUST** treat an unknown tag as `UNDEFINED` rather
than erroring.

---

## 6. Compression

When the compression flag (§4.1) is set, the metadata block and the
payload block are **each** compressed independently with zlib. A
receiver **MUST** decompress both before parsing.

Compression reduces large payloads materially but adds fixed overhead;
a sender **SHOULD** set the flag only when the uncompressed size makes
it worthwhile and **MUST NOT** assume the receiver can infer
compression from anything other than the flag.

---

## 7. Conformance

### An implementation **MUST**:

- operate at the highest protocol version both peers support (§2);
- support at least one text encoding and negotiate it in the handshake
  (§3);
- never send binary frames on a sub-version-2 connection (§2);
- encode and decode the binary header exactly as in §4.1, including
  trailing-bit padding;
- map message types to their 5-bit codes per §4.2 and reject
  unassigned codes;
- honour the binary payload tag (§5), treating unknown tags as
  `UNDEFINED`;
- compress and decompress metadata and payload independently when the
  compression flag is set (§6).

### An implementation **MUST NOT**:

- treat the text-encoding choice as a security property (§3);
- send a binary frame whose 5-bit type code is unassigned (§4.2).

---

## See also

- **HIVEMIND-MSG-1** — the envelope and message-type registry being
  encoded.
- **HIVEMIND-CRYPTO-1** — the handshake that negotiates version,
  encoding, and cipher, and the encryption applied to these bytes.
- **HIVEMIND-NODE-1** — what the encoded message types mean for
  routing.
- **HIVEMIND-TRANSPORT-1** — the carriers that move these frame bytes.
- **HIVEMIND-AUDIO-1** — the meaning of the binary payload tags (§5).
