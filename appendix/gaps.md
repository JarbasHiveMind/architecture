# §7 — Known Gaps and Planned Work

> ⚠️ **AI-generated draft — not yet fully reviewed.** Supplementary
> context, not normative. Verify before relying on it.

The spec set now covers the wire, transport, audio, mesh, admission,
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

## Conformance corpus and tooling

There is still no `hivemind-spec-tools` analogue — no reference encoder/
decoder, no link-checker, no machine-checkable conformance corpus
(handshake transcripts, frame fixtures, policy-chain verdict vectors,
query-stream transcripts). The `hivescope` in-process topology simulator
is the natural home for executable conformance tests against these
specs.

## CI

This repository ships no CI, matching the prose-only OpenVoiceOS
architecture repo. A future addition could wire markdown link-checking
and a spec-header lint through the org's shared workflows.
