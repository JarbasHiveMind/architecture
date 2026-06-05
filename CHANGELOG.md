# Changelog

Each entry records a versioned change to a specification in this
repository. Each specification is versioned independently, starting at
version 1. Every pull request that alters normative content bumps the
affected spec's `Version` field and adds an entry here.

## HIVEMIND-MSG-1 — HiveMessage Envelope and Message Types

### 2

- §3 — clarified that the registry is canonical: `PONG` is not a type
  (keepalive is the bidirectional `PING`), and `QUERY`/`CASCADE`/
  `RENDEZVOUS` have no binary encoding (cross-reference to WIRE-1
  §4.2–§4.3).
- §5 — `route` entries are structured hops (each naming its forwarding
  node in a `source` field), not bare node-identifier strings; loop
  prevention is keyed on a hop naming the node.

### 1

- Initial draft.

## HIVEMIND-WIRE-1 — Wire Encoding and Binary Framing

### 2

**Reconciles the binary message-type table with the MSG-1 registry.**

- §4.2 — code `8` is now **reserved** (was a distinct `PONG`, which is
  not an MSG-1 registry type); code `11` is **reserved**. Senders MUST
  NOT emit either; receivers reject reserved codes as malformed.
- §4.3 (new) — `QUERY`, `CASCADE`, and `RENDEZVOUS` have no binary code
  and MUST be sent as text-encoded frames, even on a version-2
  connection; receivers MUST accept mixed binary/text frames on one
  connection.

### 1

- Initial draft.

## HIVEMIND-CRYPTO-1 — Handshake, Identity and Session Encryption

### 2

- §3.2 — the password handshake is the **baseline** mode every
  implementation MUST support; the asymmetric (public-key) handshake is
  marked **optional and provisional**, with deployments needing strong
  authentication directed to the password mode until it is fully
  specified.

### 1

- Initial draft.

## HIVEMIND-TRANSPORT-1 — Transport Bindings

### 2

- §5 (MQTT), §6 (Usenet) — both bindings explicitly marked **Provisional**
  (specified ahead of a reference implementation); conformance against
  them is provisional until one exists.

### 1

- Initial draft.

## HIVEMIND-AUDIO-1 — Audio Binary Transport

### 2

- §2 — clarified endpointing authority: for a `RAW_AUDIO` stream the
  **hub** detects utterance boundaries; local silence-gating by the
  sender does not transfer that authority. STT-tag payloads remain
  pre-endpointed by the satellite (one utterance per payload).
- §4, §6 — removed dependence on the withdrawn capability-advertisement
  spec; a hub avoids sending `TTS_AUDIO` to peers it knows lack audio
  output without reference to a formal capability set.

### 1

- Initial draft.

## HIVEMIND-AGENT-1 — Answering-Backend (Agent) Contract

### 2

- §4.3 — replaced the prescriptive "bound the number of in-flight
  gatherings" with an outcome requirement (never let never-completed
  `CASCADE` state accumulate without limit); the enforcement mechanism
  is the implementation's choice.

### 1

- Initial draft.

## HIVEMIND-NODE-1 — Node Roles, Relay Topology and Routing

### 1

- Initial draft.

## HIVEMIND-DISCOVERY-1 — Hub Discovery and Pairing

### 1

- Initial draft.

## HIVEMIND-POLICY-1 — Policy Admission Chain

### 1

- Initial draft.

## HIVEMIND-BRIDGE-1 — Voice-OS Bridge Conformance

### 1

- Initial draft.
