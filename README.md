# HiveMind Formal Specifications

Formal, implementation-agnostic specifications for a **distributed
voice-assistant mesh**: the Layer-2 protocol by which lightweight
satellite devices connect to servers, authenticate, and exchange
messages across an encrypted, policy-governed network.

This repository is the **source of truth** for how HiveMind nodes talk
to each other and what their data shapes mean. The specs are written
generically, so any tool, in any language, over any transport, can
implement them.

### What HiveMind is

HiveMind is a **protocol and a mesh**, not a product. Lightweight
**satellite** devices connect to a **server** over an authenticated,
encrypted link. The server admits each satellite through a policy
chain and routes messages between it and an answering backend. Servers
can themselves connect upstream to other servers, forming nested,
multi-tier topologies.

HiveMind is **Layer 2** over a voice operating system's **Layer 1**.
Layer 1 (the voice OS) owns utterance handling, the intent pipeline,
skills, and the session. Layer 2 (HiveMind) owns *who may participate
and what they may do*: discovery, authentication, encryption,
admission, and topology. The seam between the two layers is itself
specified. See **HIVEMIND-BRIDGE-1** and its conformance to the
voice-OS bridge and session specs.

> ⚠️ **Draft.** Specs in this repository are at **Draft** status.
> Implementations are being brought into conformance step by step, so
> current HiveMind behavior may not yet match these documents. Where
> it diverges, that is a known implementation bug, not a defect in the
> specification (see *Authority* below). The notice will be removed
> when a spec reaches a stable status.

---

## Goals

- **Interoperability.** Multiple implementations (servers, satellites,
  transport plugins, bridges, in any language) can target the same
  observable contract instead of reverse-engineering each other's code.
- **Stability.** Implementation churn no longer drifts the contract.
  Each spec is a versioned document. Behavior changes go through a
  pull request with a version bump.
- **Adoption.** The specs are transport- and implementation-agnostic,
  so other projects can adopt the mesh protocol, the wire format, or
  the admission model without buying into any single implementation.

The specs cover formats and contracts only. They do not mandate the
programming language, internal design, storage, threading, or
transport. Those choices belong to the implementer. What they fix is
the **observable contract**.

---

## Authority

These specifications are **prescriptive, not descriptive**. They
define the intended architecture. They are not a transcript of how any
current code behaves. Where an implementation diverges from a spec
here, that divergence is a **bug in the implementation**, not in the
specification.

Anyone is free to **adopt** these specifications and free to **propose
changes** to them through a pull request (see [contributing] below).
Adoption is voluntary. Conformance, once adopted, is not.

[contributing]: #contributing

---

## Specifications

### Wire stack: how one link works

| ID | Document | Version | Status |
|----|----------|---------|--------|
| HIVEMIND-MSG-1 | [HiveMessage Envelope and Message Types](hivemind-msg-1.md) | 1 | Draft |
| HIVEMIND-WIRE-1 | [Wire Encoding and Binary Framing](hivemind-wire-1.md) | 1 | Draft |
| HIVEMIND-CRYPTO-1 | [Handshake, Identity and Session Encryption](hivemind-crypto-1.md) | 1 | Draft · protocol-version-3 Noise handshake provisional |
| HIVEMIND-TRANSPORT-1 | [Transport Bindings](hivemind-transport-1.md) | 1 | Draft · MQTT/Usenet bindings provisional |
| HIVEMIND-AUDIO-1 | [Audio Binary Transport](hivemind-audio-1.md) | 1 | Draft |

### Mesh stack: how the network behaves

| ID | Document | Version | Status |
|----|----------|---------|--------|
| HIVEMIND-NODE-1 | [Node Roles, Relay Topology and Routing](hivemind-node-1.md) | 1 | Draft |
| HIVEMIND-DISCOVERY-1 | [Server Discovery and Pairing](hivemind-discovery-1.md) | 1 | Draft |

### Admission and integration stack: who is allowed, who handles

| ID | Document | Version | Status |
|----|----------|---------|--------|
| HIVEMIND-POLICY-1 | [Policy Admission Chain](hivemind-policy-1.md) | 1 | Draft |
| HIVEMIND-BRIDGE-1 | [Voice-OS Bridge Conformance](hivemind-bridge-1.md) | 1 | Draft |
| HIVEMIND-AGENT-1 | [Answering-Backend (Agent) Contract](hivemind-agent-1.md) | 1 | Draft |

Each spec carries its own scope statement, normative body, and
conformance section. Open the document for the full picture. The
tables above are only an index.

**Reading order by role:**
- *Building a satellite?* MSG-1, then WIRE-1, CRYPTO-1, DISCOVERY-1.
  Add AUDIO-1 if it streams voice.
- *Writing a transport plugin?* TRANSPORT-1, then WIRE-1, MSG-1,
  CRYPTO-1.
- *Operating or extending a server?* MSG-1, then NODE-1, POLICY-1,
  AGENT-1, BRIDGE-1.
- *Writing an answering backend?* AGENT-1, then BRIDGE-1 and POLICY-1.
  Add AUDIO-1 if it does STT/TTS.
- *Integrating a voice OS behind a server?* BRIDGE-1, then the SESSION
  and POLICY references it cites.
- *Surveying the architecture?* [appendix/overview.md](appendix/overview.md).

For background, including design rationale, comparisons, the
catalogue of known divergences from current code, and known gaps, see
[APPENDIX.md](APPENDIX.md) (index) or browse by topic under
[appendix/](appendix/). For term definitions, see
[GLOSSARY.md](GLOSSARY.md). For the version history of each spec, see
[CHANGELOG.md](CHANGELOG.md).

---

## Relationship to the voice-OS specifications

HiveMind is the **Layer-2** bridge in front of a voice operating
system's **Layer-1**. **HIVEMIND-BRIDGE-1** conforms, normatively, to
the voice-OS bridge and session specifications: **OVOS-BRIDGE-1**,
**OVOS-SESSION-1**, and **OVOS-SESSION-2**, which live in the
[OpenVoiceOS/architecture](https://github.com/OpenVoiceOS/architecture)
repository. That spec defines exactly how a HiveMind server stamps
identity, preserves session fidelity, and injects admission decisions
as session mutations when a mesh message crosses into a Layer-1 bus.

---

## Versioning and status

This repository is **private and pre-public**. Until it is made
public, **every specification is Version 1**. The drafts are mutable
and evolve in place. There are no compatibility classes or version
increments yet. Version numbers, compatibility classes, and the
"citable frozen state" discipline begin at public launch. Until then,
changes may be committed directly. (The spec-document `Version` is
distinct from the **HiveMind protocol version** negotiated on the
wire: the deployed protocol has a real v0-v3 ladder that these V1
drafts describe.)

Each change that alters normative content **SHOULD** add a
corresponding entry to [CHANGELOG.md](CHANGELOG.md) recording the
evolution of the Version 1 drafts.

PRs that touch only the non-normative material, such as
[APPENDIX.md](APPENDIX.md) and [appendix/](appendix/) files,
[GLOSSARY.md](GLOSSARY.md), this README, or examples, do not require a
version bump.
