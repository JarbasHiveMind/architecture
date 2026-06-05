# §1 — About the HiveMind Specifications

> ⚠️ **AI-generated draft — not yet fully reviewed.** Supplementary
> context, not normative. Verify before relying on it.

## The mesh

HiveMind is a distributed voice-assistant **mesh**. Lightweight
satellite devices — a mic puck, a terminal, a browser tab, an ESP32 —
connect to a hub that authenticates them, decides what each is allowed
to do, and routes their messages to an answering backend (an OVOS
stack, an LLM persona, a media player). Hubs nest: a kitchen hub can be
a satellite of a house hub, which can be a satellite of a cloud hub.

The mesh's defining idea is that **the topology itself is access
control**. A device reaches only what its key and its position in the
mesh allow. There is no global namespace of capabilities a client picks
from; there is a path from a client, through hubs that each admit or
deny, to a backend.

## The two-layer model

The specs draw a hard line between two layers:

- **Layer 1 — the voice OS.** Utterance handling, the intent pipeline,
  skills, dialogue, and the session carrier. In the OpenVoiceOS world
  this is specified by `OpenVoiceOS/architecture` (OVOS-MSG-1,
  OVOS-SESSION-1/2, OVOS-PIPELINE-1, …). Layer 1 assumes its
  participants are already trusted.

- **Layer 2 — HiveMind.** Discovery, authentication, encryption,
  admission, and mesh routing. Layer 2 answers *who may participate and
  what may they do*, the questions Layer 1 deliberately leaves out of
  scope.

HIVEMIND-BRIDGE-1 is the seam. It is a *conformance* spec: it says how a
HiveMind hub satisfies OVOS-BRIDGE-1 and honours OVOS-SESSION-1/2 when a
mesh message crosses into a Layer-1 bus — stamping `source`, preserving
the session, and injecting admission decisions as session mutations.

## The stack taxonomy

The eleven specs group into three stacks:

- **Wire stack** — what travels over one link: the HiveMessage envelope
  and its message types (MSG-1), how it is encoded and binary-framed
  (WIRE-1), how it is authenticated and encrypted (CRYPTO-1), the
  carriers that move the frames (TRANSPORT-1), and how audio rides the
  binary tags (AUDIO-1).
- **Mesh stack** — how the network behaves: node roles and the routing
  of broadcast/propagate/escalate/cascade/query across nested
  topologies (NODE-1), how a satellite finds a hub in the first place
  (DISCOVERY-1), and what it advertises about itself once connected
  (CAP-1).
- **Admission and integration stack** — who is allowed and who handles:
  the fail-closed policy chain (POLICY-1), the answering-backend
  contract (AGENT-1), and the voice-OS bridge conformance (BRIDGE-1).

## Reference implementations

The specs are abstracted from a working implementation, principally
`hivemind-core` (the hub), `hivemind-bus-client` (the satellite
foundation library, package `hivemind_bus_client`), `hivemind-plugin-manager`
(the plugin factories), and the transport plugins
(`hivemind-websocket-plugin`, `hivemind-http-plugin`, the planned
`hivemind-mqtt-protocol`, `hivemind-usenet`). `poorman_handshake`
provides the PBKDF2/RSA handshake; `z85base91` provides encodings.
None of these names appear in the normative bodies — they live here.
