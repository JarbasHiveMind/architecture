# §7 — Known Gaps and Planned Work

> ⚠️ **AI-generated draft — not yet fully reviewed.** Supplementary
> context, not normative. Verify before relying on it.

The spec set now covers the wire, transport, audio, mesh, capability,
admission, agent, and bridge contracts (eleven specs). Remaining gaps,
in rough priority order:

## Message-type registry reconciliation

The enum/binary-table mismatch (`PONG`, `RENDEZVOUS`, value 11) noted in
divergences §5 remains unresolved and is the clearest open
inconsistency. Resolving it is a coordinated MSG-1 + WIRE-1 revision and
needs a decision from the maintainers (is `PONG` a first-class type, or
folded into `PING`? does `RENDEZVOUS` get a binary code?). It is left
open deliberately rather than guessed at in a version bump.

## Capability schema maturity (HIVEMIND-CAP-1)

CAP-1 is forward-looking: it specifies the *mechanism* for capability
advertisement, but the well-known fact vocabulary (§3) is deliberately
small and current nodes advertise none of it. As real consumers appear
(media routing, screen-aware skills), the vocabulary will grow and some
facts may want structure CAP-1 does not yet pin (codec lists, multi-rate
audio). Treat CAP-1 §3 as a seed, not a finished registry.

## Raw-audio format completeness (HIVEMIND-AUDIO-1)

AUDIO-1 §2 pins the **default** PCM format (16 kHz / 16-bit / mono) and
allows metadata overrides for sample rate and width, but does not yet
specify multi-channel audio, alternate codecs, or a chunk-size/framing
contract for `RAW_AUDIO` streams. These can be added as metadata facts
without a breaking change.

## Transport binding maturity (HIVEMIND-TRANSPORT-1)

The WebSocket and HTTP bindings are grounded in shipping code; the MQTT
binding is specified from an implementation-ready design but has no
reference implementation, and the Usenet binding is experimental. As
MQTT ships, its §5 normative text should be checked against the
implementation and tightened where the design left choices open
(reconnect/clean-session semantics, topic ACLs).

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
