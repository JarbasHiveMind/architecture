# §6 — Implementer Reference

> ⚠️ **AI-generated draft — not yet fully reviewed.** Supplementary
> context, not normative. Verify before relying on it.

Quick lookup tables collected from the normative specs.

## Message types (MSG-1 §3)

Wire strings are **normative** in MSG-1 §3; binary codes per WIRE-1
§4.2; `text-only` means no binary code — sent as a text-encoded frame
even on a v2 connection (WIRE-1 §4.3). Codes 0–12 are assigned with no
gaps; 13–31 are unassigned and a receiver rejects them as malformed.

| Type | Wire value (string) | Binary code | Routing intent |
|---|---|---|---|
| `HANDSHAKE` | `shake` | 0 | Cipher/key negotiation |
| `BUS` | `bus` | 1 | Carry a Layer-1 bus message |
| `SHARED_BUS` | `shared_bus` | 2 | Passive bus event |
| `BROADCAST` | `broadcast` | 3 | Downstream to all children |
| `PROPAGATE` | `propagate` | 4 | All neighbours, both directions |
| `ESCALATE` | `escalate` | 5 | Upstream to authority |
| `HELLO` | `hello` | 6 | Identity announcement |
| `QUERY` | `query` | 7 | NL query, stop at first answer |
| `CASCADE` | `cascade` | 8 | Scatter/gather query |
| `PING` | `ping` | 9 | Map / keepalive |
| `RENDEZVOUS` | `rendezvous` | 10 | Rendezvous exchange |
| `BINARY` | `bin` | 12 | Raw bytes container |
| `INTERCOM` | `intercom` | text-only | Peer-to-peer, end-to-end |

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

## Noise handshake (CRYPTO-1 §3)

| Item | Value |
|---|---|
| Patterns | `Noise_XXpsk2` (default, MUST) · `Noise_KKpsk0` (pre-provisioned keys, MAY) |
| Mandatory suite | `25519_ChaChaPoly_SHA256` |
| Optional suite | `25519_AESGCM_SHA256` |
| PSK | 32 bytes: provisioned key, or argon2id/PBKDF2-SHA256(password, SHA-256(server node_id)) |
| Prologue | canonical JSON (sorted keys, `,` `:`, UTF-8) of the server's cleartext `HELLO` + parameter `HANDSHAKE` payloads, + the selected Noise protocol name |
| Session | Noise transport `CipherState`s, implicit counter nonces (replay/order enforced) |
| Admission | access key presented to the transport binding, as at every other version |

## Registered deny codes (POLICY-1 §6)

| Code | Source | Meaning |
|---|---|---|
| `acl_disallowed_type` | message-type gate | type not in client whitelist |
| `policy_error` | chain runner | policy or mutation raised |
| `policy_chain_unavailable` | fallback | chain could not be built |
| `backend_unavailable` | delivery | message admitted, backend not reachable; a report, not a denial |
| `persona_id_substituted` | bridge persona resolution | requested persona not loaded, session resolved to the server's own value (BRIDGE-1 §4.3); a report, not a denial |

A deployment policy mints its own codes, which POLICY-1 §6 does not
register.

## Layer-2 vs Layer-1 — what lives where (BRIDGE-1 §5)

| Concern | Layer | Carried in |
|---|---|---|
| Allowed message types | Layer 2 | Client mesh credentials (not the session) |
| Blacklisted skills/intents/pipelines | Layer 1 | The `session` object, injected at the bridge |
| `source` / `destination` routing keys | Layer 1 | Message context, stamped by the bridge |
| Mesh `route` / `source_peer` | Layer 2 | HiveMessage context |

## Connection negotiation (WIRE-1 §2)

Every connection runs the mandatory Noise handshake (CRYPTO-1 §3);
there is no protocol-version ladder and no version floor. Framing is
settled by capability negotiation in the handshake — the text encoding
(§3) and whether binary framing (§4) is available — and every
post-handshake message is encrypted.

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
