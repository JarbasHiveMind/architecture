# §6 — Implementer Reference

> ⚠️ **AI-generated draft — not yet fully reviewed.** Supplementary
> context, not normative. Verify before relying on it.

Quick lookup tables collected from the normative specs.

## Message types (MSG-1 §3)

Wire strings are **normative** in MSG-1 §3; binary codes per WIRE-1
§4.2; `text-only` means no binary code — sent as a text-encoded frame
even on a v2 connection (WIRE-1 §4.3).

| Type | Wire value (string) | Binary code | Routing intent |
|---|---|---|---|
| `HANDSHAKE` | `shake` | 0 | Cipher/key negotiation |
| `BUS` | `bus` | 1 | Carry a Layer-1 bus message |
| `SHARED_BUS` | `shared_bus` | 2 | Passive bus event |
| `BROADCAST` | `broadcast` | 3 | Downstream to all children |
| `PROPAGATE` | `propagate` | 4 | All neighbours, both directions |
| `ESCALATE` | `escalate` | 5 | Upstream to authority |
| `INTERCOM` | `intercom` | 6 | Peer-to-peer, end-to-end |
| `PING` | `ping` | 7 | Map / keepalive |
| *(reserved)* | — | 8 | reserved (legacy `PONG`, not a type) |
| `HELLO` | `hello` | 9 | Identity announcement |
| `THIRDPRTY` | `3rdparty` | 10 | User-land |
| *(reserved)* | — | 11 | reserved / unassigned |
| `QUERY` | `query` | text-only | NL query, stop at first answer |
| `CASCADE` | `cascade` | text-only | Scatter/gather query |
| `RENDEZVOUS` | `rendezvous` | text-only | Rendezvous exchange |
| `BINARY` | `bin` | 12 | Raw bytes container |

## Binary payload tags (WIRE-1 §5)

| Value | Tag | Handling |
|---|---|---|
| 0 | `UNDEFINED` | Opaque |
| 1 | `RAW_AUDIO` | Continuous mic stream |
| 2 | `NUMPY_IMAGE` | Image as numeric array |
| 3 | `FILE` | File to store (name in metadata) |
| 4 | `STT_AUDIO_TRANSCRIBE` | Transcribe, return transcript |
| 5 | `STT_AUDIO_HANDLE` | Transcribe and act |
| 6 | `TTS_AUDIO` | Speech to play back |

## Text encodings (WIRE-1 §3)

`JSON-B64`, `JSON-URLSAFE-B64`, `JSON-B91`, `JSON-Z85B`, `JSON-Z85P`,
`JSON-B32`, `JSON-HEX`.

## Session ciphers (CRYPTO-1 §4, versions 0–2)

`CHACHA20-POLY1305`, `AES-GCM` (AES-256-GCM). 12-byte unique IV per
message; PBKDF2-SHA-256 key derivation for the password handshake.

## Noise handshake, version 3 (CRYPTO-1 §3.4)

| Item | Value |
|---|---|
| Patterns | `Noise_XXpsk2` (default, MUST) · `Noise_KKpsk0` (pre-provisioned keys, MAY) |
| Mandatory suite | `25519_ChaChaPoly_SHA256` |
| Optional suite | `25519_AESGCM_SHA256` |
| PSK | 32 bytes: provisioned key, or argon2id/PBKDF2-SHA256(password, SHA-256(server node_id)) |
| Prologue | exact bytes of the server's cleartext `HELLO` + parameter `HANDSHAKE` |
| Session | Noise transport `CipherState`s, implicit counter nonces (replay/order enforced) |
| Admission | access key in first encrypted `HELLO`, or HMAC-SHA256(key, challenge ‖ h) |

## Registered deny codes (POLICY-1 §6)

| Code | Source | Meaning |
|---|---|---|
| `acl_disallowed_type` | message-type gate | type not in client whitelist |
| `policy_error` | chain runner | policy or mutation raised |
| `policy_chain_unavailable` | fallback | chain could not be built |

Deployment-policy codes (minted by individual policies, **not**
registered in POLICY-1 §6):

| Code | Source | Meaning |
|---|---|---|
| `session_id_default_forbidden` | bridge/session policy | unauthorized use of reserved default session |

## Layer-2 vs Layer-1 — what lives where (BRIDGE-1 §5)

| Concern | Layer | Carried in |
|---|---|---|
| Allowed message types | Layer 2 | Client mesh credentials (not the session) |
| Blacklisted skills/intents/pipelines | Layer 1 | The `session` object, injected at the bridge |
| `source` / `destination` routing keys | Layer 1 | Message context, stamped by the bridge |
| Mesh `route` / `source_peer` | Layer 2 | HiveMessage context |

## Protocol versions (WIRE-1 §2)

| Version | Framing | Key exchange | Compression | Encryption |
|---|---|---|---|---|
| 0 | JSON | Pre-shared key | None | optional |
| 1 | JSON | Password handshake | None | optional |
| 2 | JSON or binary | Password handshake | Optional | optional |
| 3 | JSON or binary | Noise handshake (CRYPTO-1 §3.4) | Optional | always |

## Transport bindings (TRANSPORT-1)

| Binding | Model | Default port | Ordering | Audio-fit | Status |
|---|---|---|---|---|---|
| WebSocket | Persistent socket | 5678 | socket FIFO | yes | reference |
| HTTP | Polled, node-side queue | 5679 | per-peer queue | no | shipping |
| MQTT | Broker pub/sub | broker's | per-topic FIFO | tolerable (QoS 0) | planned |
| Usenet | Store-and-forward poll | — | article order | no | experimental |

## Default raw-audio format (AUDIO-1 §2)

signed 16-bit PCM, little-endian · 16000 Hz · mono. Overridable per
payload via `sample_rate` / `sample_width` metadata.

## Binary metadata by tag (AUDIO-1 §5)

| Tag | Metadata fields |
|---|---|
| `RAW_AUDIO` / `STT_AUDIO_*` | `sample_rate`, `sample_width`; `lang` (STT) |
| `TTS_AUDIO` | `lang`, `utterance`, `file_name` |
| `FILE` | `file_name` |
| `NUMPY_IMAGE` | `camera_id` |

## Query streaming (AGENT-1 §4)

ordered chunks (each tagged with the query id) → `hive.query.complete`
control `BUS` message on the answered path. A **decline** sends no
completion and triggers escalation (AGENT-1 §5).
