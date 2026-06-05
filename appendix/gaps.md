# §7 — Known Gaps and Planned Work

> ⚠️ **AI-generated draft — not yet fully reviewed.** Supplementary
> context, not normative. Verify before relying on it.

The current spec set covers the wire, mesh, admission, and bridge
contracts. Known gaps, in rough priority order:

## HIVEMIND-AGENT-1 — the answering-backend contract

NODE-1 §5 specifies the *streaming envelope* around a `QUERY` (chunks in
order, a completion terminator, escalate-on-empty) but treats the
backend that produces the chunks as out of scope. A dedicated
HIVEMIND-AGENT-1 should pin the agent-plugin contract: the
natural-language-query generator, its chunk-then-sentinel shape, the
backend's relationship to the Layer-1 bus, and how a binary handler
fits in for STT/TTS. This is the most-requested next spec.

## A formal transport-binding spec

WIRE-1 fixes the bytes but says nothing about how a transport carries
them. The WebSocket binding is the reference; HTTP polling, MQTT
(topic scheme, QoS, last-will), and Usenet each have their own framing
and lifecycle. A HIVEMIND-TRANSPORT-1 (or per-transport bindings) would
make the transport-plugin contract conformance-checkable. The MQTT
design is already worked out in implementation notes and is the obvious
first binding to formalize.

## Capability discovery

OVOS-BRIDGE-1 §1 names capability discovery (does this participant have
a mic, a screen?) as a Layer-2 concern, but no HiveMind spec defines how
a satellite advertises its hardware features to the hub. This belongs
in the mesh stack, likely alongside DISCOVERY-1 or in the HELLO
exchange.

## Raw-audio format

WIRE-1 §5 names the `RAW_AUDIO` / `STT_AUDIO_*` tags but, like the code,
leaves the sample format, rate, and chunk framing unspecified (see
divergences §5). An audio-binary binding should pin these.

## Message-type registry reconciliation

The enum/binary-table mismatch (`PONG`, `RENDEZVOUS`, value 11) noted in
divergences §5 should be resolved in a coordinated MSG-1 + WIRE-1
revision.

## Tooling and conformance corpus

There is no `hivemind-spec-tools` analogue yet — no reference encoder/
decoder, no link-checker, no machine-checkable conformance corpus
(handshake transcripts, frame fixtures, policy-chain verdict vectors).
The `hivescope` in-process topology simulator is the natural home for
executable conformance tests against these specs.

## CI

This repository ships no CI, matching the prose-only OpenVoiceOS
architecture repo. A future addition could wire markdown link-checking
and a spec-header lint through the org's shared workflows.
