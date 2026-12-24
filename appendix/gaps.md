# §7 — Known Gaps and Planned Work

> ⚠️ **AI-generated draft — not yet fully reviewed.** Supplementary
> context, not normative. Verify before relying on it.

The spec set covers the wire, transport, audio, mesh, admission,
agent, and bridge contracts (ten specs). Remaining gaps, in rough
priority order:

## Capability advertisement

A formal capability-advertisement spec was drafted (the former
HIVEMIND-CAP-1) and then **withdrawn**: it specified a mechanism no
implementation had validated, and shipping a spec ahead of code would
have let the first implementer define the de-facto schema in conflict
with it. The need remains real — OVOS-BRIDGE-1 §1 names capability
discovery as a Layer-2 concern — but it should be specified *after* a
node actually advertises something beyond a site identifier, so the
spec describes reality rather than guessing at it.

## Durable device identity

HIVEMIND-AGENT-1 §3.2 delivers a response whose `destination` names a peer
that holds no connection any more to no peer. A delayed event a device
asked for therefore does not reach that device after it reconnects,
because a peer identity is per connection by design (HIVEMIND-BRIDGE-1
§3.1).

This entry no longer claims a missing mechanism. A server already derives
a **durable** namespace for a client's Layer-1 sessions from that client's
durable credential record, so a session minted before a drop is intended to
stay addressable after it (BRIDGE-1 §4).

That namespace is keyed on the credential row and not on the connection, and
the shipped derivation has an open defect (HiveMind-core#434): two live
connections presenting one access key, whose messages declare the same
session name, can resolve to one Layer-1 session. The mechanism this entry
leans on then breaks the isolation **MUST** of BRIDGE-1 §4 two
sections earlier, and the durable half has to be reached without it. The
entry states the intent, not a solved mechanism. What is absent is a rule that binds a
pending response to that namespace rather than to the connection that
asked. That is a decision about what the wire carries, so no mechanism is
specified here until one is chosen, and the per-connection peer identity
is not the thing to change.

## Raw-audio format completeness (HIVEMIND-AUDIO-1)

AUDIO-1 §2 pins the **default** PCM format (16 kHz / 16-bit / mono) and
allows metadata overrides for sample rate and width, but does not yet
specify multi-channel audio, alternate codecs, or a chunk-size/framing
contract for `RAW_AUDIO` streams. These can be added as metadata facts
without a breaking change.

## Transport binding maturity (HIVEMIND-TRANSPORT-1)

The WebSocket and HTTP bindings are grounded in shipping code; the MQTT
and Usenet bindings carry an explicit **Provisional** marker (§5, §6)
because they are specified ahead of a reference implementation. As MQTT
ships, its §5 normative text should be checked against the
implementation, the Provisional marker dropped, and the choices the
design left open tightened (reconnect/clean-session semantics, topic
ACLs).

## A Layer-1 `source` is unique, and the text does not say whether it must also be unguessable

HIVEMIND-BRIDGE-1 §3.1 requires that the identifier a server stamps into
`source` is **unique** for each peer, and that the values of the peers a
server fronts are **distinct**. It does not say whether one peer can
**construct** another peer's value. No clause in this set does. The words
about guessing and entropy are in HIVEMIND-CRYPTO-1, about secrets, and
they do not reach a routing key.

The shipped mint is constructible. `HiveMind-core` builds the value from
the name carried by the transport binding and the session identifier the
client declares, joined by `::`. A satellite configured `kitchen` that
declares the session `kitchen` is `kitchen::kitchen`, which another client
can write down without observation. The server also holds an unguessable
identity, derived from its own public key and the durable client record,
but that value goes into the session key and not into `source`.

The value is also published. A client announces its own
`name::session_id` string in the `peer` field of a `PING` payload, and a
client node table keys on the value it reads there. So the identifier is
observable on the mesh as well as constructible from configuration.

No consumer reads a part out of it: nothing in the fleet splits the value,
and every consumer treats it as an opaque string. The cost of a change of
shape is therefore in the places that **build** the same string, not in a
parser.

The gap is the rule and not the mint. An identifier that a message is
routed on, logged under and keyed by must say in the text whether it is
permitted to be guessable, and if it is not, what it is derived from. A
change of shape is a change to a field the wire shows, so it needs a
decision as well as a clause.

## Conformance corpus and tooling

`hivemind-spec-tools` is the reference wire codec and fixture corpus for
WIRE-1: hand-derived binary-frame fixtures, a runner that scores a shipped
`hivemind-websocket-client` against them, and a mutation tripwire that
proves the fixtures can fail. It covers the frame layout and the metadata
block. Still missing from the corpus: handshake transcripts (CRYPTO-1 §3.3
prologue vectors), policy-chain verdict vectors (POLICY-1 §3), and
query-stream transcripts (NODE-1 §5). `hivemind-test-harness` carries the
executable MUST-level checks for those areas against live `hivescope`
topologies; each new corpus area should land there first and be promoted
to fixtures once the wire shape is stable.

## Crypto audit findings

The crypto audit of the handshake and session layer produced ten findings.
Each is listed with where it stands. A finding is closed only when the
spec clause and the reference implementation both hold it. **The fixes are
in the prereleases of the implementation only.** The stable release
`hivemind-core` 4.0.0 has no Noise handshake, so it does not have the fixes
that depend on that handshake.

| # | finding | status |
|---|---|---|
| 1 | password handshake was not a PAKE, so a passive observer could crack the session key offline | closed: the Noise handshake with the password-derived PSK is the sole key exchange, `Noise_XXpsk2` mandatory and `Noise_KKpsk0` optional for pinned peers, with no legacy fallback (CRYPTO-1 §3, §3.2, §3.4) |
| 2 | asymmetric handshake had no forward secrecy and trusted the server on the same connection | closed: Noise ephemerals give forward secrecy, and the static key is pinned in the client database and enforced on every later handshake (§3.5) |
| 3 | `crypto_required` was advertised but not enforced on inbound frames | closed: every session is encrypted, and a cleartext frame other than HELLO or HANDSHAKE is rejected and the peer disconnected (§3.5) |
| 4 | no replay protection, and the AEAD carried no sequence binding | closed: the Noise `CipherState` counter nonce makes a replayed, reordered or dropped frame fail to decrypt and abort the session (§3.5) |
| 5 | INTERCOM origin signatures were never verified, so any peer could forge an origin | closed: the signature is verified against the pinned key, a missing key or signature fails closed, unsigned forms are refused, and the pin is kept in the client database so a later HELLO cannot move it, including after a listener restart (CRYPTO-1 §4; `hivemind-core` 48e87b6) |
| 6 | access key in the URL query string | withdrawn: the access key is an identifier, not a secret (§3.6) |
| 7 | handshake transcript unauthenticated, allowing downgrade | closed: the Noise prologue binds the exact HELLO and HANDSHAKE bytes; a mismatch aborts (§3.3) |
| 8 | AES-GCM used a 16-byte random nonce against a 12-byte spec | closed for the v3 session, where nonces are the Noise counter and `25519_ChaChaPoly_SHA256` is the mandatory suite (§3.1, §3.5). The random-nonce code survives only in the client's pre-v3 path, kept for one stable cycle for old servers |
| 9 | wrong password detected only on the first data frame | closed: a wrong PSK fails the Noise handshake itself and the connection is rejected (§3.3) |
| 10 | binary-frame decoder trusted `metadata_len` and derived offsets | closed: the spec fixes the field width and requires a receiver to read exactly the stated length, and the decoder rejects a `metadata_len` that runs past the end of the frame with one typed error (WIRE-1 §4.1; `hivemind-websocket-client` cc00a0a) |

The audit's compression note asked whether WIRE-1 §6 should forbid
compressing secret-bearing frames. It stays a SHOULD. An INTERCOM payload
is ciphertext plus a signature and mixes no session secret with caller
data, so the compression side-channel precondition is absent on the frame
the wire layer can see. Whether an application payload mixes secret and
attacker-influenced data is not something a wire specification can
classify.

One accepted residual is written into CRYPTO-1 §4 itself: the first
presenter of a credential owns its pin, because a HELLO asserts a key
without proving possession of it. A leaked credential is a pin-seizure
risk until an out-of-band anchor exists.

A second accepted residual is in CRYPTO-1 §3.4: a node that knows a valid
access key can get one handshake answer and test password guesses against
it offline. The access key is an identifier and not a secret (§3.6), so
other people can know it. A strong password is the defence. The limit on
failed handshakes does not stop the offline work, because one answer is
enough for it. A PAKE for the first pairing would remove the guess, and
none is planned.

## CI

The Markdown Check workflow lints the Markdown files and checks the links on
each pull request. A spec-header lint does not exist.
