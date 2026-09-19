# Wire Encoding and Binary Framing Specification

**Spec ID:** HIVEMIND-WIRE-1 · **Version:** 1 · **Status:** Draft

This document defines how a **HiveMessage** (HIVEMIND-MSG-1) is
serialized for transport: the connection's capability negotiation
(§2), the text encodings (§3), the compact binary frame layout (§4),
and the handling tags carried with binary payloads (§5).

It builds on **HIVEMIND-MSG-1** (the envelope) and is consumed by any
transport that carries HiveMessages as byte streams. The choice of
transport — WebSocket, HTTP, MQTT, or other — is out of scope; this
spec fixes the bytes, not the carrier.

The key words **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**,
**MAY**, and **RECOMMENDED** are used as in RFC 2119.

---

## 1. Scope

This specification defines:

- the **connection's mandatory handshake and capability negotiation**
  (§2) — what framing a connection may carry;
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

## 2. Connection and capability negotiation

Every connection runs the Noise handshake (**HIVEMIND-CRYPTO-1 §3**)
before any application message. The handshake is mandatory: there is
no cleartext, pre-shared-key, or password alternative, and a peer that
cannot complete it is rejected. There is no connection
protocol-version ladder and no version floor to negotiate — a
connection either establishes the Noise session or it does not, and
every post-handshake message is encrypted by the Noise transport
ciphers (**HIVEMIND-CRYPTO-1 §3.5**).

What a connection may carry is settled by **capability negotiation**
inside that handshake, not by a version number. The server advertises
the framing capabilities it offers — the text **encodings** it accepts
(§3) and whether it supports **binary framing** (`binarize`) — and the
node states the encodings it accepts and whether it can send and
receive binary frames (**HIVEMIND-CRYPTO-1 §3.3**). These lists are
preference-ordered and bound into the Noise handshake prologue and hash
(**HIVEMIND-CRYPTO-1 §3.3**), so tampering with a capability list
aborts the handshake.

A node **MUST** send only encodings and frame kinds the peer
advertised: it **MUST NOT** send a binary frame (§4) unless the peer
announced binary framing, and **MUST NOT** use a text encoding (§3) the
peer did not offer. A capability the peer did not advertise is
unavailable on that connection; a node falls back to a mutually
supported text encoding.

The server also advertises `max_protocol_version` alongside these
capabilities (**HIVEMIND-CRYPTO-1 §3.3** step 2). This is a one-way
capability signal a version-aware node uses to decide whether the peer
speaks the Noise handshake this spec requires — it is not the version
ladder or version floor disclaimed above: the field is never negotiated
down, and a peer that cannot complete the handshake is rejected no
matter what value it advertised.

Independently of this negotiation, a binary frame **MAY** carry its own
optional per-frame **frame-format version** byte (§4.1). That byte
versions the binary frame layout — a framing detail carried in the
frame itself — not the connection or the handshake; the two are
separate axes.

---

## 3. Text encodings

When a message is framed as text, its JSON serialization is wrapped in
a negotiated **encoding** so that the encrypted bytes survive any
transport. A node **MUST** announce the encodings it accepts during
the handshake (**HIVEMIND-CRYPTO-1 §3.3** preference lists) and
**MUST NOT** offer an encoding it does not implement. The registered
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

A node **MUST** support at least one registered encoding; negotiation
selects an encoding only when both peers offer it.

Encodings differ only in transport-safety and density; they carry the
same JSON. A node **MUST NOT** treat the choice of encoding as
security-relevant — confidentiality and integrity come from
**HIVEMIND-CRYPTO-1**, not from the encoding.

---

## 4. Binary frame

When both peers negotiate binary framing (§2), a
message **MAY** be sent as a compact binary frame instead of a text
encoding. The frame begins with a bit-packed header, followed by a
metadata block and then the payload block.

### 4.1 Header layout

```text
[0…=left_padding] <1=start_marker> <1=versioned_bit> [<8=frame_format_version>] <5=msg_type> <1=compression_bit> <8=metadata_len> <metadata bytes> [<4=binary_payload_tag>] <payload bits>
```

| Field | Bits | Meaning |
|---|---|---|
| Start marker | 1 | Always `1`; used for bit-alignment. |
| Versioned flag | 1 | `1` if a frame-format-version byte follows. |
| Frame-format version | 8 | Present only when the versioned flag is `1`. |
| Message type | 5 | The message type, encoded per §4.2 (up to 32 types). |
| Compression flag | 1 | `1` if the payload and metadata are zlib-compressed (§6). |
| Metadata length | 8 | Length, in bytes, of the metadata block. |

The **frame-format version** is a separate axis from the connection
(§2): it versions this frame layout, not the handshake. The
frame format defined by this section is frame-format version **1** —
the value a sender emits when it sets the versioned flag. A receiver
**MUST** reject a frame whose frame-format version it does not
implement.

The metadata-length field is **8 bits**, so a binary frame carries at
most **255 bytes** of metadata. This is a hard limit of the frame
layout, not a deployment setting. A sender **MUST NOT** build a frame
whose metadata block exceeds it, and **MUST** either shorten the
metadata, rely on compression (§6) to bring the encoded block under
the limit, or send the message as a text frame (§3) instead. A
receiver reads exactly the stated number of bytes, so an over-long
block does not truncate cleanly: it makes every field after the
metadata unreadable.

After the header come the **metadata bytes**. When — and only when —
the message type is `BINARY`, a bit-packed 4-bit **binary payload tag**
(§5) immediately follows the metadata block. The **payload** then
occupies **all remaining bits** of the frame.

**Metadata-block encoding.** The metadata block is the UTF-8 encoding of
a JSON object whose members are the key/value fields defined for the
frame — for a `BINARY` frame, the fields its payload tag requires
(**HIVEMIND-AUDIO-1 §5**). `metadata_len` counts the on-wire bytes of the
block; when the compression flag is set those are the compressed bytes
(§6), and the JSON encoding described here is of the block before that
compression. A frame with no metadata fields carries the empty object
`{}`, whose uncompressed length is two bytes: a sender **SHOULD** emit
this canonical form, and **MAY** instead emit a zero-length block
(`metadata_len` = 0) as a space optimization. A receiver **MUST** decode
the block as a UTF-8 JSON object, and **MUST** treat a zero-length block
as an equivalent empty field set without attempting to parse it; a block
that (after decompression) is not a valid UTF-8 JSON object makes the
frame malformed, and a receiver **MUST** reject it. A receiver **MUST
NOT** reject a frame for carrying metadata members it does not
recognize; unknown members are ignored.

The frame is byte-aligned at the **front**: a sender **MUST** prepend
zero bits until the total frame length is a multiple of 8, and a
receiver **MUST** skip leading zero bits until the first `1` bit, which
is the start marker.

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
| 6 | `HELLO` |
| 7 | `QUERY` |
| 8 | `CASCADE` |
| 9 | `PING` |
| 10 | `RENDEZVOUS` |
| 12 | `BINARY` |

Codes **0–10** and **12** are assigned. Code **11** was `THIRDPRTY`,
a type **HIVEMIND-MSG-1 §3** removed. The code stays reserved: a
revision **MUST NOT** give it to another type.

Code **11** and codes **13–31** are **unassigned**. A sender **MUST
NOT** emit them, and a receiver **MUST** reject a frame carrying one as
malformed
rather than mapping it to any type. The 5-bit width reserves room for
future types without changing the header layout; new codes are
assigned only by a revision of this specification, continuing from 13.

A receiver **MUST** map an assigned 5-bit value back to its message
type. This assignment is **frozen**: it is the wire contract that
existing decoders implement, so a revision **MUST NOT** renumber an
assigned code, even to make the ordering tidier.

### 4.3 Types with no binary encoding

The table in §4.2 covers every registry type (**HIVEMIND-MSG-1 §3**)
except one. `INTERCOM` has **no binary code** and **MUST** be sent as
a text-encoded frame (§3), even on a connection that uses binary
framing for other messages. Such a connection therefore mixes binary
frames (for `BUS`, `BINARY`, and the other coded types) with text
frames (for `INTERCOM`) as needed, and a receiver **MUST** accept both
forms on the same connection.

This follows from what `INTERCOM` carries: an end-to-end encrypted
envelope addressed to a public key (**HIVEMIND-CRYPTO-1 §4**), whose
ciphertext and origin signature are already base64 text. Binary
framing would add a second encoding layer over bytes that relaying
nodes must pass through untouched.

---

## 5. Binary payload tags

A `BINARY` message (type 12) carries opaque bytes. Because the bytes
themselves describe nothing, a **4-bit binary payload tag** — bit-packed
between the metadata block and the payload bits (§4.1), and present only
when the message type is `BINARY` — tells the receiver how to handle the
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

Compression happens **before** encryption (**HIVEMIND-CRYPTO-1**
encrypts the compressed bytes), so the ciphertext length leaks the
compressed size. Compressing a payload that mixes **secret data with
attacker-influenced data** creates a compression side-channel
(CRIME-class): an attacker who can vary its contribution and observe
ciphertext lengths can recover the secret. An implementation
**SHOULD** disable compression for such payloads.

---

## 7. Message segmentation over the Noise transport

The Noise session (**HIVEMIND-CRYPTO-1 §3.5**) carries each encrypted
message as one Noise transport message, and a single transport message
holds at most **65535 bytes**, of which the AEAD tag consumes 16. A
serialized message — a text encoding (§3) or a binary frame (§4) — that
does not fit in one transport message is split into ordered **segments**
and reassembled by the receiver. Segmentation is below the encoding
layer: it applies to both text and binary framings, and a message that
fits in one transport message is sent unsegmented.

Each transport message begins with a one-byte **segment marker** that
precedes the serialized bytes it carries:

| Marker | Meaning |
|--------|---------|
| single-text | the whole message, a text encoding (§3) |
| single-binary | the whole message, a binary frame (§4) |
| first-text | the first segment of a segmented text message |
| first-binary | the first segment of a segmented binary message |
| more | a middle segment |
| last | the final segment |

A message that fits in one transport message is sent with a **single**
marker and is byte-for-byte what an unsegmented implementation sends. A
larger message is sent as a **first** segment (whose marker records
whether the reassembled bytes are text or binary), zero or more **more**
segments, and a **last** segment. A sender **MUST** keep each segment's
payload within the transport-message limit, and — because the Noise
nonce is strictly sequential (**HIVEMIND-CRYPTO-1 §3.5**) — **MUST**
place all segments of one message on the wire contiguously and in order,
never interleaving the segments of two messages on the same connection
direction.

A receiver reassembles in arrival (nonce) order: a **single** segment is
the complete message; a **first** segment opens a reassembly buffer and
records the text/binary kind; **more** and **last** segments append to
it; the **last** segment completes the message, which is then decoded
per its recorded kind. A receiver **MUST** reject, as a fatal transport
error, a **more** or **last** segment that arrives with no open buffer,
a **first** or **single** segment that arrives while a buffer is already
open (the previous message never completed), and a reassembly that
exceeds a bounded byte cap. The **cap** bounds the memory one message
may force a receiver to allocate; its value is an implementation setting
and is not negotiated.

---

## 8. Conformance

### An implementation **MUST**:

- complete the mandatory Noise handshake before any application
  message, and negotiate the framing capabilities in that handshake
  (§2);
- support at least one text encoding, negotiate the encoding in the
  handshake, and never offer an encoding it does not implement (§3);
- send only the encodings and frame kinds the peer advertised: never a
  binary frame the peer did not announce support for, never a text
  encoding the peer did not offer (§2, §3);
- encode and decode the binary frame exactly as in §4.1, including the
  front zero-padding to byte alignment, and reject frames whose
  frame-format version it does not implement (§4.1);
- reject a frame whose metadata block, after decompression, is not a
  valid UTF-8 JSON object (§4.1);
- map message types to their 5-bit codes per §4.2 and reject
  unassigned codes;
- honour the binary payload tag (§5), treating unknown tags as
  `UNDEFINED`;
- compress and decompress metadata and payload independently when the
  compression flag is set (§6);
- segment a message that exceeds the Noise transport-message limit and
  reassemble it in order, keeping each segment within the limit and the
  segments of one message contiguous, and reject a malformed segment
  sequence or an over-cap reassembly as a fatal transport error (§7).

### An implementation **MUST NOT**:

- treat the text-encoding choice as a security property (§3);
- send a binary frame whose 5-bit type code is unassigned (§4.2);
- send a binary frame whose metadata block exceeds 255 bytes (§4.1);
- interleave the segments of two messages on one connection direction
  (§7).

---

## See also

- **HIVEMIND-MSG-1** — the envelope and message-type registry being
  encoded.
- **HIVEMIND-CRYPTO-1** — the mandatory handshake that negotiates the
  framing capabilities, encoding, and cipher, and the encryption
  applied to these bytes.
- **HIVEMIND-NODE-1** — what the encoded message types mean for
  routing.
- **HIVEMIND-TRANSPORT-1** — the carriers that move these frame bytes.
- **HIVEMIND-AUDIO-1** — the meaning of the binary payload tags (§5).
