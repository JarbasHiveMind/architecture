# §5 — Divergences from Current HiveMind Code

> ⚠️ **AI-generated draft — not yet fully reviewed.** Supplementary
> context, not normative. Verify before relying on it.

The specs are prescriptive. Where current code differs, the code is the
thing to fix. Known divergences and inconsistencies at the time of
writing:

## Message-type enum vs. binary encoding table (resolved in v2)

The `HiveMessageType` enum in `hivemind_bus_client/message.py` lists
`RENDEZVOUS` and `THIRDPRTY` and has no `PONG`, while the binary
message-type table in the community-docs protocol page assigned
`PONG = 8`, omitted `RENDEZVOUS`/`QUERY`/`CASCADE`, and left value `11`
unassigned. The specs **reconcile** this rather than reproduce it:
MSG-1 v2 §3 declares the enum the canonical registry (no `PONG`); WIRE-1
v2 §4.2 marks codes `8` and `11` **reserved**, and §4.3 states that
`QUERY`/`CASCADE`/`RENDEZVOUS` have **no** binary code and travel as
text frames even on a v2 connection. The on-the-wire community-docs
table predates this and should be updated to match (drop `PONG`, mark
`8`/`11` reserved, note the text-only types).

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

## Protocol version 3 (Noise) has no implementation yet

CRYPTO-1 §3.4 specifies protocol version 3 — a Noise `XXpsk2`/`KKpsk0`
authenticated key exchange — ahead of any implementation, which is why
it carries a **Provisional** marker. Mapping to current code:
`poorman_handshake`'s `PasswordHandShake` (hSub verifier + PBKDF2) and
`HandShake` (RSA-OAEP key transport) implement the *legacy* §3.2 modes
and would be superseded on v3 connections by a Noise library (e.g.
`noiseprotocol`/`dissononce` in Python); `hivemind-core`'s
`HiveMindClientConnection` and the websocket client's handshake state
machine gain a v3 branch keyed off the negotiated protocol version;
the `?authorization=` query parameter in `hivemind-bus-client` is
dropped for v3 connections in favour of in-channel admission (§3.4.6);
`NodeIdentity` grows an X25519 static key plus the `trusted_keys`
pinning store §3.4.5 requires. The legacy v2 path stays for
interoperability until v3 adoption is broad.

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
constants and the server's `sample_rate=16000`/`sample_width=2` fallbacks,
but multi-channel, alternate codecs, and `RAW_AUDIO` chunk framing
remain open (gaps §). WIRE-1 §5 still only names the tags.

## `route` entry shape (fixed in v2)

Early MSG-1 §5 described `route` as a list of bare node-identifier
strings. The code's route entries are **structured hops** — dicts whose
`source` names the forwarding node — and route-aware response return
walks them back. MSG-1 v2 §5 corrects this: a hop is a structured entry
naming its forwarding node, and loop prevention is keyed on a hop naming
the node.

## Capability advertisement: spec withdrawn

A capability-advertisement spec (HIVEMIND-CAP-1) was drafted and then
**withdrawn**. Current code carries `site_id`, `session`, and `pubkey`
in the encrypted HELLO but **no structured capability set**. Rather than
ship a spec ahead of any implementation — and risk the first implementer
defining a schema in conflict with it — capability advertisement is
deferred until a node advertises something real (see `gaps.md`). AUDIO-1
v2 consequently speaks of a server "knowing" a peer lacks audio output
without pinning *how* it knows.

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
`None` before any chunk. Both cause the server to escalate without sending
`hive.query.complete`. The persona agent unconditionally yields `None`
at the end, so an answered persona query completes; a no-backend agent
declines. Implementations should keep these two outcomes wire-distinct,
as the spec requires.
