# §5 — Divergences from Current HiveMind Code

> ⚠️ **AI-generated draft — not yet fully reviewed.** Supplementary
> context, not normative. Verify before relying on it.

The specs are prescriptive. Where current code differs, the code is the
thing to fix. Known divergences and inconsistencies at the time of
writing:

## Message-type enum vs. binary encoding table

The `HiveMessageType` enum in `hivemind_bus_client/message.py` lists
`RENDEZVOUS` and `THIRDPRTY` and has no `PONG`. The binary
message-type encoding table in the community-docs protocol page assigns
`PONG = 8`, omits `RENDEZVOUS`, leaves value `11` unassigned, and puts
`BINARY` at `12`. WIRE-1 §4.2 reproduces the binary encoding table as
the on-wire authority for binary frames; MSG-1 §3 reproduces the enum
as the type registry. The two should be reconciled: either `PONG`
becomes a first-class type in the registry or it is folded into `PING`
semantics, and `RENDEZVOUS` should be given a binary code if it is ever
to travel in a binary frame. This is the clearest open inconsistency.

## Mycroft-era node roles

The `HiveMindNodeType` enum still carries Mycroft-flavoured names —
`FAKECROFT`, and comments referencing "mycroft-core" and the
"mycroft-bus." NODE-1 §2 generalizes the role set ("answering backend"
rather than "mycroft-core") and omits `FAKECROFT` from the normative
table as an implementation detail rather than an architectural role.
Code comments should be de-Mycrofted to match.

## Protocol-version naming

`ProtocolVersion` in `hivemind-core` enumerates `ZERO`/`ONE`/`TWO`.
WIRE-1 §2 refers to these as versions 0/1/2 and frames version 2 as the
one that *adds binary*, version 1 as the one that *adds the password
handshake*, and version 0 as JSON-with-preshared-key. The code's inline
comments map ONE → handshake and TWO → binary, consistent with the
spec; no behavioural divergence, only naming style.

## `crypto_required` and unencrypted control

The handshake exchange (CRYPTO-1 §3) is conducted in cleartext by
design, then `crypto_required` governs whether *post-handshake*
cleartext is dropped. Implementations vary in how strictly they enforce
`crypto_required`; the spec makes dropping mandatory once advertised.

## Admin flag semantics

`is_admin` on a connection is honoured inconsistently across policies in
current code. POLICY-1 §2 fixes the intent: the chain runner gives the
flag no weight; only individual policies that choose to branch on it do.
Policies that implicitly assume admin exemption should be made explicit.

## Binary payload "raw audio" underspecification

`HiveMindBinaryPayloadType.RAW_AUDIO` is documented in code with a
"TODO spec exactly what raw audio means." WIRE-1 §5 names the tag and
its handling intent but, like the code, does not yet pin the audio
sample format, rate, or framing. That belongs in a future revision or a
dedicated audio-transport spec.
