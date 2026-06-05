# §6 — Implementer Reference

> ⚠️ **AI-generated draft — not yet fully reviewed.** Supplementary
> context, not normative. Verify before relying on it.

Quick lookup tables collected from the normative specs.

## Message types (MSG-1 §3)

| Type | Wire value (string) | Binary code (WIRE-1 §4.2) | Routing intent |
|---|---|---|---|
| `HANDSHAKE` | `shake` | 0 | Cipher/key negotiation |
| `BUS` | `bus` | 1 | Carry a Layer-1 bus message |
| `SHARED_BUS` | `shared_bus` | 2 | Passive bus event |
| `BROADCAST` | `broadcast` | 3 | Downstream to all children |
| `PROPAGATE` | `propagate` | 4 | All neighbours, both directions |
| `ESCALATE` | `escalate` | 5 | Upstream to authority |
| `INTERCOM` | `intercom` | 6 | Peer-to-peer, end-to-end |
| `PING` | `ping` | 7 | Map / keepalive |
| `PONG` | — | 8 | (binary table only; see divergences §5) |
| `HELLO` | `hello` | 9 | Identity announcement |
| `THIRDPRTY` | `3rdparty` | 10 | User-land |
| `QUERY` | `query` | — | NL query, stop at first answer |
| `CASCADE` | `cascade` | — | Scatter/gather query |
| `RENDEZVOUS` | `rendezvous` | — | Rendezvous exchange |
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

## Session ciphers (CRYPTO-1 §4)

`CHACHA20-POLY1305`, `AES-GCM` (AES-256-GCM). 12-byte unique IV per
message; PBKDF2-SHA-256 key derivation for the password handshake.

## Registered deny codes (POLICY-1 §6)

| Code | Source | Meaning |
|---|---|---|
| `acl_disallowed_type` | message-type gate | type not in client whitelist |
| `policy_error` | chain runner | policy or mutation raised |
| `policy_chain_unavailable` | fallback | chain could not be built |
| `session_id_default_forbidden` | bridge/session policy | unauthorized use of reserved default session |

## Layer-2 vs Layer-1 — what lives where (BRIDGE-1 §5)

| Concern | Layer | Carried in |
|---|---|---|
| Allowed message types | Layer 2 | Client mesh credentials (not the session) |
| Blacklisted skills/intents/pipelines | Layer 1 | The `session` object, injected at the bridge |
| `source` / `destination` routing keys | Layer 1 | Message context, stamped by the bridge |
| Mesh `route` / `source_peer` | Layer 2 | HiveMessage context |

## Protocol versions (WIRE-1 §2)

| Version | Framing | Key exchange | Compression |
|---|---|---|---|
| 0 | JSON | Pre-shared key | None |
| 1 | JSON | Password handshake | None |
| 2 | JSON or binary | Password handshake | Optional |
