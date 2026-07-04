# Changelog

Each entry records a versioned change to a specification in this
repository. Each specification is versioned independently, starting at
version 1. Every pull request that alters normative content bumps the
affected spec's `Version` field and adds an entry here.

## HIVEMIND-MSG-1 — HiveMessage Envelope and Message Types

### 3

- §3 — the canonical JSON wire string for each message type is now
  normative (a `Wire string` column in the registry table); `HELLO` is
  bidirectional (server sends it unencrypted on connect, node sends its
  own after key establishment).
- §4 — `PING` carries a plain mapping (`flood_id`, `peer`, `site_id`,
  `timestamp`), not a nested HiveMessage; it travels wrapped inside a
  `PROPAGATE`, is answered by a `PING` with the same `flood_id`, and is
  deduplicated by seen `flood_id`.
- Terminology — the role formerly called *hub* is renamed **server**
  throughout.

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

### 3

- §2 — version negotiation corrected: the server advertises
  `min_protocol_version`/`max_protocol_version` in the handshake; the
  node does not echo a version field; binary frames may carry their own
  optional per-frame version byte.
- §4.1 — the frame bit-layout is fully specified: front zero-padding to
  byte alignment (receivers skip leading zeros to the first `1` start
  bit), the 4-bit binary payload tag placed between the metadata block
  and the payload (present only for `BINARY`), and the payload
  occupying all remaining bits.
- §4.2 — code 8 stated as a plain reservation rule (MUST NOT emit,
  MUST NOT reuse), without historical narration.
- §4.3 — the rationale for uncoded wrapper types is registry
  history/compatibility, not payload nesting.
- Terminology — the role formerly called *hub* is renamed **server**
  throughout.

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

### 3

- §2, §3 — public-key transmission corrected: `HELLO`/`HANDSHAKE` are
  exempt from encryption; the server's public key travels in the clear in
  its initial `HELLO`, the node's public key in the clear in its
  asymmetric-mode handshake reply, and the node repeats its key in the
  post-establishment encrypted `HELLO`.
- §3.1 — the handshake steps now enumerate the negotiated fields:
  the server's parameter advertisement (`handshake`, versions, `binarize`,
  `preshared_key`, `password`, `crypto_required`, `encodings`,
  `ciphers`), the node's preference-ordered reply (`binarize`,
  `encodings`, `ciphers`, `envelope` or `pubkey`), and the server's
  selection (`envelope`, `encoding`, `cipher`).
- §3.2 — removed time-anchored language from the asymmetric-mode
  guidance.
- Terminology — the role formerly called *hub* is renamed **server**
  throughout.

### 2

- §3.2 — the password handshake is the **baseline** mode every
  implementation MUST support; the asymmetric (public-key) handshake is
  marked **optional and provisional**, with deployments needing strong
  authentication directed to the password mode until it is fully
  specified.

### 1

- Initial draft.

## HIVEMIND-TRANSPORT-1 — Transport Bindings

### 3

- §3 — WebSocket credential presentation is normative: the client
  connects with a URL query parameter `authorization` valued
  `base64(useragent + ":" + access_key)`.
- §3, §7 — WebSocket is the only binding **RECOMMENDED** for real-time
  audio (softened from "suitable", reconciling with §5's QoS-0 audio
  allowance).
- §5 — the MQTT topic scheme (client-to-server, server-to-client, retained
  status topic per satellite) is prescriptive.
- Terminology — the role formerly called *hub* is renamed **server**
  throughout.

### 2

- §5 (MQTT), §6 (Usenet) — both bindings explicitly marked **Provisional**
  (specified ahead of a reference implementation); conformance against
  them is provisional until one exists.

### 1

- Initial draft.

## HIVEMIND-AUDIO-1 — Audio Binary Transport

### 3

- §2 — aligned the `RAW_AUDIO` transport requirement with §7's
  conditional MUST NOT (never over an unfit transport where a
  persistent, low-latency one is available).
- Terminology — the role formerly called *hub* is renamed **server**
  throughout.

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

### 3

- §5 — a decline is wire-invisible to the originator: intermediate
  nodes escalate silently; only a declining node with no upstream sends
  the originator a `hive.query.timeout` error response carrying
  `query_id` and `error: "no_answer"`.
- Terminology — the role formerly called *hub* is renamed **server**
  throughout.

### 2

- §4.3 — replaced the prescriptive "bound the number of in-flight
  gatherings" with an outcome requirement (never let never-completed
  `CASCADE` state accumulate without limit); the enforcement mechanism
  is the implementation's choice.

### 1

- Initial draft.

## HIVEMIND-NODE-1 — Node Roles, Relay Topology and Routing

### 2

- §1 — the answering-backend contract is defined in HIVEMIND-AGENT-1
  (the scope statement no longer flags it as planned).
- §4 — `PING` routing aligned with MSG-1 §4: `PROPAGATE`-wrapped,
  answered by a `PING` with the same `flood_id`, deduplicated by seen
  `flood_id`.
- §5 — a declined query escalates silently; a declining node with no
  upstream returns `hive.query.timeout` to the originator
  (cross-reference to HIVEMIND-AGENT-1 §5).
- Terminology — the role formerly called *hub* is renamed **server**
  throughout.

### 1

- Initial draft.

## HIVEMIND-DISCOVERY-1 — Server Discovery and Pairing

### 2

- §2.2 — removed the implementation-flavoured "via a presence
  component" from the mDNS method.
- Terminology — the role formerly called *hub* is renamed **server**
  throughout.

### 1

- Initial draft.

## HIVEMIND-POLICY-1 — Policy Admission Chain

### 2

- §2 — every inbound message crosses the message-type gate (§4); the
  full chain applies to application-content messages (`BUS`, `BINARY`).
- §3, §4 — corrected the HIVEMIND-BRIDGE-1 mutation-boundary citations
  to §5.
- Terminology — the role formerly called *hub* is renamed **server**
  throughout.

### 1

- Initial draft.

## HIVEMIND-BRIDGE-1 — Voice-OS Bridge Conformance

### 2

- Header — the OVOS-BRIDGE-1 pin is version 2; citations re-verified
  against that version.
- §3.3 — topology hiding cites OVOS-BRIDGE-1 §3.2.
- §4.1 — the default-session prohibition is stated as a Layer-2 policy
  this specification adds on top of OVOS-BRIDGE-1, which itself permits
  remote use of the reserved id.
- §5 — the injection point cites OVOS-BRIDGE-1 §4.1 and the §3.4.1
  transparent-relay carve-out.
- §6 — the ordering MUST is stated as a HiveMind tightening of
  OVOS-BRIDGE-1 §5's SHOULD, not attributed to it.
- Terminology — the role formerly called *hub* is renamed **server**
  throughout.

### 1

- Initial draft.
