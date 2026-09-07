# §5 — Divergences from Current HiveMind Code

> ⚠️ **AI-generated draft — not yet fully reviewed.** Supplementary
> context, not normative. Verify before relying on it.

The specs are prescriptive. Where current code differs, the code is the
thing to fix. Known divergences and inconsistencies at the time of
writing:

## Message-type enum vs. binary encoding table (resolved in v2)

The `HiveMessageType` enum in `hivemind_bus_client/message.py` lists
`RENDEZVOUS` and has no `PONG`, while the binary message-type table in
the community-docs protocol page assigned `PONG = 8`, omitted
`RENDEZVOUS`/`QUERY`/`CASCADE`, and left value `11` unassigned. The
specs **reconcile** this rather than reproduce it: MSG-1 v2 §3 declares
the enum the canonical registry (no `PONG`); WIRE-1 v2 §4.2 marks code
`11` **reserved**, and §4.3 states that `QUERY`/`CASCADE`/`RENDEZVOUS`
have **no** binary code and travel as text frames even on a v2
connection. The on-the-wire community-docs table predates this and
should be updated to match (drop `PONG`, mark `11` reserved, note the
text-only types).

## Mycroft-era node roles

The `HiveMindNodeType` enum still carries Mycroft-flavoured names —
`FAKECROFT`, and comments referencing "mycroft-core" and the
"mycroft-bus." NODE-1 §2 generalizes the role set ("answering backend"
rather than "mycroft-core") and omits `FAKECROFT` from the normative
table as an implementation detail rather than an architectural role.
Code comments should be de-Mycrofted to match.

## Protocol-version enum retained in code

`ProtocolVersion` in `hivemind-core` still enumerates
`ZERO`/`ONE`/`TWO`/`THREE`. The spec no longer describes a
protocol-version ladder: WIRE-1 §2 collapses it, because the Noise
handshake (CRYPTO-1 §3) is the sole, mandatory key exchange and the
former lower versions carried the removed cleartext and password
mechanisms. The code enforces the collapse by rejecting any connection
that cannot complete the Noise handshake; the remaining enum values are
labels for that history, not a negotiated ladder. Not a behavioural
divergence.

## `crypto_required` and unencrypted control

The handshake exchange (CRYPTO-1 §3) is conducted in cleartext by
design, then `crypto_required` governs whether *post-handshake*
cleartext is dropped. Implementations vary in how strictly they enforce
`crypto_required`; the spec makes dropping mandatory once advertised.

## Admin flag semantics

Not a divergence. POLICY-1 §2 now states the real split: the chain
runner gives `is_admin` no weight, and the privileges the flag does
carry live outside the runner — the `BROADCAST` origination check, the
reserved-session gate, and any policy that chooses to branch on it.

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
deferred until a node advertises something real (see `gaps.md`).
AUDIO-1 §4 consequently states no rule about suppressing `TTS_AUDIO`
for a peer with no audio output: nothing on the wire tells a server
that a peer has none.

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

## WebSocket TLS defaults to a self-signed certificate (TRANSPORT-1 §2, §3)

Not a divergence. `hivemind-core` generates a self-signed certificate
and `hivemind-bus-client` defaults to `self_signed=True`
(`cert_reqs=CERT_NONE`, hostname check off). This is correct by design.
HiveMind does not rely on TLS for its security. The Noise handshake
mutually authenticates the peers against the site password and binds the
cleartext HELLO and HANDSHAKE bytes into its transcript, so on-path
tampering aborts the connection; its transport ciphers then resist replay
by an active attacker (**HIVEMIND-CRYPTO-1 §3**, **TRANSPORT-1 §2**). A
mesh therefore runs fully over plaintext `ws://` or over TLS with any
certificate. TLS is complementary transport hardening a deployment MAY
add — for example a reverse proxy that terminates a verifiable
certificate — never a HiveMind conformance requirement. A deployment
that also wants TLS-level peer authentication sets `self_signed=False`
and provisions a verifiable certificate.

## MQTT topic segments carry the access key (TRANSPORT-1 §5)

The MQTT binding uses the access key as the per-satellite topic
segment. This is **not** a divergence. The access key is a semi-public,
username-like identifier, not a secret, so a broker, its access-control
configuration, and its logs may hold it. TRANSPORT-1 §5 leaves
obscuring the satellite identifier a **MAY**, for deployments that do
not trust the broker with metadata.

## Payload-format checks cover `RAW_AUDIO` only (AUDIO-1 §2)

AUDIO-1 §2 requires a receiver to reject a payload whose stated format
it cannot process. The shipped audio component applies the check to
`RAW_AUDIO` only. An `STT_AUDIO_TRANSCRIBE` or `STT_AUDIO_HANDLE`
payload that states an unsupported format goes to the recognizer
anyway. The requirement covers the STT tags too.

## No per-peer outbound queue (BRIDGE-1 §6)

BRIDGE-1 §6 requires outbound delivery to a peer to pass through one
ordered queue. `hivemind-core` writes each Layer-1 response to the
peer's transport from the bus-handler thread that produced it, so two
responses produced together race and can arrive out of order.

## No originator-side query watchdog (AGENT-1 §6, NODE-1 §5)

NODE-1 §5 and the AGENT-1 conformance list require an originator to
treat a query as failed when neither a chunk, a completion, nor a
timeout arrives within a configured interval. No shipped client has
this watchdog, so a client that loses an intermediate node waits for a
chunk that never arrives.

## The INTERCOM trust-anchor store is in-memory (CRYPTO-1 §4)

CRYPTO-1 §4 requires fail-closed origin verification against a pinned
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

## Resolved

Entries below were divergences and are not any more. They are kept so
a reader who remembers them does not go looking for the bug again.

- **The Noise handshake.** CRYPTO-1 §3 is implemented on both
  sides — server-side handshake state machine, client-side initiator,
  X25519 static keys, TOFU pinning, and the transport `CipherState`
  session — and is exercised by the test suite. §3 is no longer
  marked provisional.
- **A directly supplied policy chain skipped the message-type gate**
  (POLICY-1 §4). The mandatory policies are now prepended to whatever
  chain the server is given, on every construction path, not only to
  the one built from configuration.
- **The reserved default session was open to any peer**
  (BRIDGE-1 §4.1). A built-in, non-removable reserved-session policy
  now denies the id to any client without administrative standing, on
  every admitted message, independent of which backend policies are
  installed. The connection-time check at `HELLO` remains as well.
- **The message-type gate fell back to a stale whitelist**
  (POLICY-1 §4, §5). A credential-store read error is now a deny, so a
  revocation issued while the store is down can not be undone by the
  connection snapshot.
- **A backend error reached the peer as silence** (AGENT-1 §3.1). An
  unreachable agent bus now produces a `hive.policy.denied` payload
  carrying the `backend_unavailable` code, on the `BUS`, `QUERY`, and
  `CASCADE` paths.
- **The admission credential in the URL query string**
  (TRANSPORT-1 §2, §3). This is no longer a divergence because the
  requirement was withdrawn: the access key is a semi-public
  identifier and the specs no longer demand in-channel presentation
  (CRYPTO-1 §3.6).
- **A mismatched session id was reshaped, not denied** (BRIDGE-1 §4).
  Withdrawn with the requirement: BRIDGE-1 §4 now specifies
  peer-chosen session ids pinned at `HELLO`, with server-side
  isolation of colliding peers, which is what the code does.
- **A query answer fanned out when the return path was unknown**
  (NODE-1 §5). `hivemind-core` binds every response to a server-recorded
  return path: it resolves the originator directly when it is a
  connected peer, else walks the recorded return-path hops (MSG-1 §5.1),
  and drops a response it cannot authorize to that peer rather than
  fanning it out. A peer that asked nothing no longer receives another
  peer's answer. See `_route_query_response` in `hivemind_core/protocol.py`.
