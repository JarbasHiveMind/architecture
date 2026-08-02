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

## Version-3 credential still travels in the URL query string (TRANSPORT-1 §2, §3)

TRANSPORT-1 §2 requires that a protocol-version-3 connection keeps the
admission credential out of every cleartext transport artifact and
presents it inside the Noise channel (CRYPTO-1 §3.4.6). No
implementation does this. `hivemind-bus-client` always appends
`?authorization=` to the WebSocket URL, `hivemind-core` requires that
query parameter before it negotiates a version, and the
encrypted-presentation path of CRYPTO-1 §3.4.6 has no code. Protocol
version 3 itself is unimplemented, so the requirement waits on the
Noise work.

## WebSocket TLS defaults to an unverified certificate (TRANSPORT-1 §3)

`hivemind-core` generates a self-signed certificate and
`hivemind-bus-client` defaults to `self_signed=True`, which sets
`cert_reqs=CERT_NONE` and disables the hostname check. Such a link is
encrypted but unauthenticated, so it gives no protection against an
active attacker on the path. TRANSPORT-1 §3 makes certificate
verification a **SHOULD** for links that cross an untrusted network,
not a conformance requirement. A deployment that wants the protection
sets `self_signed=False` and provisions a verifiable certificate.

## MQTT topic segments carry the access key (TRANSPORT-1 §5)

The MQTT binding uses the access key as the per-satellite topic
segment. This is **not** a divergence. The access key is a semi-public,
username-like identifier, not a secret, so a broker, its access-control
configuration, and its logs may hold it. TRANSPORT-1 §5 leaves
obscuring the satellite identifier a **MAY**, for deployments that do
not trust the broker with metadata.

## A directly supplied policy chain skips the message-type gate (POLICY-1 §4)

POLICY-1 §4 requires the message-type gate first in every chain.
`hivemind-core` force-adds the gate to a chain that it builds from
configuration, but it uses a chain passed at construction as given. A
caller can therefore run a server with no gate. The force-add belongs
on the chain, not on one construction path.

## The message-type gate falls back to a stale whitelist (POLICY-1 §4, §5)

The gate reads the whitelist from the credential store for each
message, and falls back to the copy taken at connect time when that
read raises. A store that is down therefore restores a revoked grant
for the life of the connection. POLICY-1 §5 asks for a fail-closed
fallback here.

## Payload-format checks cover `RAW_AUDIO` only (AUDIO-1 §2)

AUDIO-1 §2 requires a receiver to reject a payload whose stated format
it cannot process. The shipped audio component applies the check to
`RAW_AUDIO` only. An `STT_AUDIO_TRANSCRIBE` or `STT_AUDIO_HANDLE`
payload that states an unsupported format goes to the recognizer
anyway. The requirement covers the STT tags too.

## A mismatched session id is reshaped, not denied (BRIDGE-1 §4)

BRIDGE-1 §4 forbids a server to reshape session fields silently.
`hivemind-core` overwrites the payload's `session_id` with the
connection's and continues, and sends no denial. A peer that names
another session cannot tell that its request was changed.

## The reserved default session is open to any peer (BRIDGE-1 §4.1)

BRIDGE-1 §4.1 requires a server to deny the OVOS-SESSION-2 reserved
device-local session id to a peer with no administrative standing.
`hivemind-core` does not deny it, so any peer reaches the Layer-1 bus
under that id.

## No per-peer outbound queue (BRIDGE-1 §6)

BRIDGE-1 §6 requires outbound delivery to a peer to pass through one
ordered queue. `hivemind-core` writes each Layer-1 response to the
peer's transport from the bus-handler thread that produced it, so two
responses produced together race and can arrive out of order.

## A backend error reaches the peer as silence (AGENT-1 §3.1)

AGENT-1 §3.1 requires an explicit error response when the backend is
unreachable. In `hivemind-core` a bus connection error escapes the
handler after the admission chain has approved the message, so the peer
receives nothing and cannot tell the failure from a lost connection.

## No originator-side query watchdog (AGENT-1 §6, NODE-1 §5)

NODE-1 §5 and the AGENT-1 conformance list require an originator to
treat a query as failed when neither a chunk, a completion, nor a
timeout arrives within a configured interval. No shipped client has
this watchdog, so a client that loses an intermediate node waits for a
chunk that never arrives.

## Query answer chunks go to every downstream node (NODE-1 §5)

NODE-1 §5 requires an answer chunk to reach the originator only.
The `hivemind-core` relay sends each chunk of a query answer to all of
its downstream nodes, so a peer that asked nothing receives another
peer's answer.

## The INTERCOM trust-anchor store is in-memory (CRYPTO-1 §5)

CRYPTO-1 §5 requires fail-closed origin verification against a pinned
public key, established by trust on first use. `hivemind-core`
implements this: `HiveMindListenerProtocol.trusted_pubkeys` maps an
access key to the PEM public key from the peer's `HELLO`, a later
`HELLO` does not move an existing pin, and an INTERCOM with no pinned
key, no signature, or a signature that fails is dropped rather than
dispatched. The store is a plain dictionary held in memory, because the
client database model has no public-key column. A restart therefore
clears every pin, and the anchor for a peer is set again from the first
`HELLO` after the restart. The window in which a new key takes a pin
reopens on each restart. A persistent store closes it.
