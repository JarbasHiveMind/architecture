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
"TODO spec exactly what raw audio means." AUDIO-1 §2 now pins the
default (16 kHz / 16-bit / mono PCM) matching the `FakeMicrophone`
constants and the hub's `sample_rate=16000`/`sample_width=2` fallbacks,
but multi-channel, alternate codecs, and `RAW_AUDIO` chunk framing
remain open (gaps §). WIRE-1 §5 still only names the tags.

## Capability advertisement does not exist yet (CAP-1)

CAP-1 is the most forward-looking spec in the set. Current code carries
`site_id`, `session`, and `pubkey` in the encrypted HELLO but **no
structured capability set** — there are no `audio.input`/`audio.output`/
`display`/`processing.*` facts on the wire. CAP-1 specifies the
mechanism (facts in the post-handshake encrypted identity message) and a
small well-known vocabulary; implementations must add it. Until they do,
every node is served under the §4 deployment defaults, which is exactly
the backward-compatible behaviour CAP-1 mandates — so the spec is
"ahead of" the code without breaking it.

## Agent query uses a fresh per-query session (AGENT-1)

The reference OVOS agent answers a `QUERY` by injecting the utterance
under a fresh, query-scoped session id and correlating `speak` responses
by a `query_id` in message context, terminating on
`ovos.utterance.handled` or a timeout. AGENT-1 abstracts this as
"ordered chunks correlated by query id, then a completion control
message," and names the Layer-2 terminator `hive.query.complete`
(the code's `QUERY_STREAM_END`). The 10-second answer timeout is an
implementation detail left out of the normative text.

## Agent "decline" is `NotImplementedError` / immediate `None`

AGENT-1 §5's decline-vs-empty-completion distinction maps to the code's
two signals: raising `NotImplementedError` (no NL backend) or yielding
`None` before any chunk. Both cause the hub to escalate without sending
`hive.query.complete`. The persona agent unconditionally yields `None`
at the end, so an answered persona query completes; a no-backend agent
declines. Implementations should keep these two outcomes wire-distinct,
as the spec requires.
