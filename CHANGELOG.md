# Changelog

This repository is **private and pre-public**: every specification is
**Version 1**, and the entries below record the evolution of those
Version 1 drafts rather than transitions between frozen versions. The
per-document `### N` subheadings are historical draft milestones, not
released versions — independent versioning and compatibility classes
begin at public launch.

## HIVEMIND-MSG-1 — HiveMessage Envelope and Message Types

### 4

- §3, §5 — corrected against the deployed wire format and the routing
  bugs it hid. The binary-coverage note in §3 named the wrong types:
  `QUERY`, `CASCADE`, and `RENDEZVOUS` do have binary codes;
  `INTERCOM` is the type that does not (see WIRE-1 §4.2–§4.3 below).
- §5 — the loop-detection identifier is now specified. A hop's
  `source` **MUST** be unique to the node and stable across
  connections — its public key — and **MUST NOT** be a per-connection
  peer name: implementations leave those on a shared default, so
  keying loop detection on them makes every node read every other
  node's hop as its own and drop legitimate traffic at the second
  relay.
- §5 — loop suppression gates **forwarding only**. A node named in a
  message's own `route` **MUST** still deliver it locally and suppress
  only the onward fan-out and upstream forward.
- §5 — a rejected or unauthenticated message **MUST NOT** be relayed
  as a side effect of being refused; a refusal is "handled", not "not
  addressed to me, keep relaying".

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

### 5

- §4.2 — the message-type table was wrong from code 6 onward and is
  replaced by the assignment the wire actually carries: 6 `HELLO`,
  7 `QUERY`, 8 `CASCADE`, 9 `PING`, 10 `RENDEZVOUS`, 11 `THIRDPRTY`,
  12 `BINARY`. Codes 0–12 are assigned with no gaps; there are no
  reserved codes. The previous table's `INTERCOM`/`PING`/`HELLO`
  placements and its "code 8 and 11 are reserved" rule described a
  registry that no implementation has ever spoken.
- §4.2 — codes 13–31 are unassigned: a sender **MUST NOT** emit them
  and a receiver **MUST** reject them as malformed rather than
  defaulting them to a type. The assignment is frozen: a revision
  **MUST NOT** renumber an assigned code.
- §4.3 — `INTERCOM`, not the wrapper types, is the one registry type
  with no binary encoding, and the reason is given: its ciphertext and
  origin signature are already base64 text that relays pass through
  untouched.

### 4

- §2 — protocol version **3** added to the ladder: JSON or binary
  framing, key exchange via the Noise handshake (CRYPTO-1 §3.4),
  optional compression, and **always-encrypted** sessions
  (`crypto_required` implicitly true; no cleartext version-3 session).
- §2 — the negotiation rule is stated for the mixed case: two
  version-3-capable peers run the Noise handshake; a version-3-capable
  peer whose counterpart's maximum is 2 or lower falls back to the
  version-2 handshake. On version 3 the advertised versions and
  offered lists are bound into the Noise prologue, so negotiation
  tampering aborts the handshake.
- §4, §4.3 — binary-framing availability phrased as "version 2 or
  higher"; the text-only wrapper-type rule phrased
  version-independently. The frame bit-layout is unchanged.

### 3

- §2 — version negotiation corrected: the server advertises
  `min_protocol_version`/`max_protocol_version` in the handshake; the
  node does not echo a version field; binary frames may carry their own
  optional per-frame version byte.
- §2, §4.1 — the per-frame version byte is a **frame-format version**,
  independent of the negotiated connection protocol version; the format
  in §4 is frame-format version 1, and a receiver MUST reject frames
  whose frame-format version it does not implement.
- §3 — a node MUST NOT offer a text encoding it does not implement; the
  full registered encoding set (B64, URL-safe-B64, B91, Z85B, Z85P, B32,
  HEX) is retained, and negotiation selects one both peers offer.
- §6 — compression-before-encryption side-channel warning (CRIME-class):
  implementations SHOULD disable compression for payloads mixing secret
  and attacker-influenced data.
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

### 5

- §3.1 — `min_protocol_version` is a **floor, not an advertisement**. A
  server **MUST** reject a handshake that completes below it, judged on
  the version actually performed rather than the version declared. A
  version-3-capable node that completes a version-2 password handshake
  against a floor of 3 **MUST** be refused; a floor that is only
  advertised is silently ignored by exactly the peer it was raised to
  exclude.
- §5 — `INTERCOM` origin verification is now **fail-closed**. The
  previous text let a target without a trust anchor process the
  message for confidentiality "without origin authenticity", which
  made authenticity opt-out: any sender could bypass verification by
  presenting no key. A target **MUST** now reject a message with no
  signature, or with no pinned key for the originator.
- §5 — the trust anchor is defined rather than deferred: trust on
  first use, pinned from the peer's `HELLO`, with a later `HELLO`
  unable to move an existing pin. Implementations **MUST** document
  that a `HELLO` asserts a key without proving possession, so the
  first presenter of a credential owns its pin.
- §5 — every payload form **MUST** be authenticated alike. A signature
  check guarding only the encrypted form is evaded by sending an
  unencrypted one, so a node that requires encryption **MUST** refuse
  plaintext `INTERCOM` payloads.
- §5 — a rejected `INTERCOM` **MUST** be dropped, not relayed onward.

### 4

**Introduces protocol version 3: a Noise-framework authenticated key
exchange, entirely in the HiveMind layer (TLS remains optional
defense-in-depth, never a dependency).**

- §3 — the handshake now has two generations: the legacy handshake of
  protocol versions 1–2 (§3.1–§3.3, unchanged in substance) and the
  Noise handshake of protocol version 3 (§3.4, new, **provisional**
  until a reference implementation exists). Peers run the generation
  matching the highest version both support.
- §3.4.1 — cipher suites: X25519 + ChaCha20-Poly1305 + SHA-256
  (`…_25519_ChaChaPoly_SHA256`) is mandatory to implement;
  AES-256-GCM (`…_25519_AESGCM_SHA256`) MAY be offered.
- §3.4.2 — handshake patterns: `Noise_XXpsk2` (default, MUST — mutual
  static-key exchange with the shared site password in the PSK slot,
  TOFU-then-pin) and `Noise_KKpsk0` (MAY — pre-provisioned static
  keys, preferred when available).
- §3.4.3 — the Noise messages map onto the existing §3.1 flow: steps
  1–2 (server cleartext `HELLO` + parameter `HANDSHAKE`) become the
  **prologue**, binding the advertised versions and offered lists so
  any downgrade or list tampering aborts the handshake; the Noise
  handshake messages ride inside `HANDSHAKE` envelopes; the encrypted
  `HELLO` is the first Noise transport message. Authentication
  failure at any step is fatal, and a wrong password fails
  cryptographically at handshake time.
- §3.4.4 — the PSK is 32 bytes: a provisioned full-entropy key
  directly, or argon2id (RECOMMENDED) / PBKDF2-HMAC-SHA256 (MAY) of
  the password salted by the server's node identifier. The PSK only
  authenticates; session keys come from the ephemeral DH, so password
  compromise never decrypts recorded sessions and observation yields
  no offline oracle.
- §3.4.5 — after `Split()` the two Noise transport `CipherState`s
  encrypt all traffic with implicit monotonic nonces: a receiver MUST
  reject out-of-order or rewound messages, giving inherent replay
  resistance and ordering (superseding §4's fresh-IV AEAD and closing
  §4.1's residual exposure for version-3 sessions); rekey or
  reconnect before nonce exhaustion; `crypto_required` is implicitly
  true (no cleartext version-3 session); static keys are pinned
  TOFU-then-pin and enforced on reconnection.
- §3.4.6 — the access key MUST NOT appear in a URL or any cleartext
  transport artifact at version 3: it is presented inside the first
  encrypted message (baseline) or as an HMAC-SHA256
  challenge–response bound to the handshake hash (optional).
- §2 — a version-3 node's identity additionally comprises a static
  X25519 key pair (its Noise static key), which MAY be distinct from
  the end-to-end-layer key pair.
- §3.3 — the out-of-band-key shortcut is scoped to versions 0–2;
  pre-provisioned keys at version 3 select the `KK` pattern instead of
  skipping the handshake.
- §4 — scoped to protocol versions 0–2; §4.1 notes that version 3
  closes the replay exposure in the HiveMind layer, with an ordered
  carrier remaining defense-in-depth only.
- §5 — forward-looking note: a future revision MAY move `INTERCOM` key
  agreement onto the Noise framework; the layer is otherwise
  unchanged.
- §6 — conformance updated for the two generations plus a
  version-3-specific MUST list; the erroneous "run the transport over
  TLS when using the password handshake" item is corrected to match
  §3.2, which requires no transport security for conformance.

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
- §3.2 — the password handshake's security posture is stated honestly:
  a cleartext hashed verifier (`IV || SHA256(IV || password)`) with a
  salt derived from cleartext IVs is open to offline dictionary attack
  by a passive observer; PBKDF2 stretching protects only the derived
  session key. Deployments SHOULD provision a high-entropy shared
  secret when the handshake may be observed (which removes the exposure
  outright) and MAY additionally shield the link; no transport security
  is required. Authentication is implicit key confirmation (a wrong
  password fails on the first encrypted frame); explicit verifier
  rejection at handshake time is RECOMMENDED.
- §4.1 (new) — the session layer provides no replay protection of its
  own; deployments exposed to active attackers SHOULD obtain it from an
  ordered, replay-protected transport or a future sequence-binding
  revision. Stated as a residual exposure, not a required transport.
- §5 — the INTERCOM signature MUST is qualified: the target MUST verify
  only when it holds an established trust anchor (a pinned public key)
  for the originator; absent one, INTERCOM provides confidentiality to
  the target without origin authenticity. Trust-anchor establishment is
  deferred to a spec revision.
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

### 5

- §2, §3 — the version-3 credential rule is restated as a requirement
  on implementations instead of as accomplished fact, and carries an
  implementation-status note: no conformant implementation exists as of
  2026-08. The reference client always appends the `authorization`
  query parameter, the reference server demands it before version
  negotiation, and the encrypted presentation of CRYPTO-1 §3.4.6 is
  unimplemented.
- §3 — corrected the TLS mitigation advice. TLS mitigates the
  URL-credential exposure only when the client verifies the
  certificate. The reference server self-signs and the reference client
  defaults to `self_signed=True` (`cert_reqs=CERT_NONE`, no hostname
  check), so the reference link is encrypted and unauthenticated.
- §2 — split the single untestable opacity MUST into two: the carrier
  and any intermediary MUST be able to treat frames as opaque bytes,
  and binding code MUST NOT alter frames or decide delivery from their
  contents. Logging and metrics are excepted, so a log line about a
  decoded frame is no longer a violation.
- §2.1 (new) — reconnection is specified. A reconnection is a new
  connection with no surviving session state, session key, or handshake
  result, and at version 3 it runs a fresh Noise handshake. A
  reconnecting peer SHOULD use bounded exponential backoff with jitter.
  Reference values (5 s initial, doubling, 60 s cap, reset on open) are
  non-normative.
- §3 — liveness is specified: ping and pong SHOULD detect a dead link,
  a missed pong within the timeout SHOULD count as a disconnect, and a
  client's ping interval SHOULD NOT exceed the server's. Reference
  defaults are a 25 to 30 s interval and a 10 to 20 s timeout.
- §4, §7 — the HTTP retention MUST is bounded. A node retains outbound
  frames until polled, until the session closes, or until a documented
  retention bound elapses. The unbounded form was a storage-exhaustion
  vector, and the shipped Redis backend already expires the queue after
  300 s.
- §5, §7 — the MQTT topic rule is raised from MAY to MUST NOT: a
  binding MUST NOT put the admission credential in a topic name or any
  other routing artifact, and SHOULD derive the routing segment from a
  non-secret identifier. The old MAY contradicted §2. The shipped
  binding uses the access key as the topic segment and does not
  conform, which the section now says.
- §6, §7 — the Usenet encryption MUST is scoped to articles that carry
  HiveMessage frames. The carrier encrypts every chunk and conforms. A
  natural-language bridge on the same newsgroup is not a frame carrier
  and was never in scope.

### 4

- §2 — the residual-exposure paragraph is scoped to protocol versions
  0–2; protocol version 3 removes those exposures inside the HiveMind
  layer (CRYPTO-1 §3.4). TLS remains, at every version, an optional
  outer wrapper.
- §2, §3 — credential carriage is binding-specific for versions 0–2
  only: on a version-3 connection the access key MUST NOT appear in
  any cleartext transport artifact; the WebSocket URL carries at most
  a non-secret routing identifier, and the credential is presented
  inside the Noise channel (CRYPTO-1 §3.4.6).

### 3

- §3 — WebSocket credential presentation is normative: the client
  connects with a URL query parameter `authorization` valued
  `base64(useragent + ":" + access_key)`.
- §3, §7 — WebSocket is the only binding **RECOMMENDED** for real-time
  audio (softened from "suitable", reconciling with §5's QoS-0 audio
  allowance).
- §5 — the MQTT topic scheme (client-to-server, server-to-client, retained
  status topic per satellite) is prescriptive.
- §2 — transport-level security (e.g. TLS) is clarified as an optional
  complement, never required: a HiveMind mesh operates fully without it.
  The residual exposures the session layer leaves on an unprotected link
  (admission credential, password-handshake verifier, replay) are named
  so deployments can weigh them against their threat model.
- §3 — the URL-query-string credential is noted as exposed to
  intermediary logs; deployments whose links cross untrusted networks
  SHOULD mitigate (e.g. `wss://`, a trusted overlay, or key rotation),
  none required for conformance.
- §6 — the Usenet binding's requirements are aligned with the carrier
  design: per-article end-to-end encryption to the peer, hSub
  addressing, and chunk/reassembly by logical-message id, sequence
  index, and count.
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
- §5 — the originator-side liveness bound of HIVEMIND-NODE-1 §5 is
  restated: no chunk, completion, or timeout within a
  deployment-configured interval means the query has failed and MAY be
  re-issued.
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
- §4 — scale-boundary note: `BROADCAST`/`PROPAGATE`/`CASCADE`/`PING`
  are unbounded floods (route-append bounds loops, not fan-out work),
  intended for small or sparse meshes; large or densely
  cross-connected meshes SHOULD impose a hop-count ceiling as a
  deployment control.
- §5 — originator-side liveness bound: an originator receiving neither
  a further chunk, `hive.query.complete`, nor `hive.query.timeout`
  within a deployment-configured interval MUST treat the query as
  failed and MAY re-issue it.
- Terminology — the role formerly called *hub* is renamed **server**
  throughout.

### 1

- Initial draft.

## HIVEMIND-DISCOVERY-1 — Server Discovery and Pairing

### 3

- §2 table, §2.1 — removed the Beacon method. It described a
  zero-dependency UDP broadcast that no implementation provides:
  HiveBeacon is archived, and what went into hivemind-presence contains
  no UDP-broadcast module. One historical line remains so nobody
  reimplements it from the old text.
- §2 table, §2.1 — mDNS is the default method, not an optional one. The
  reference server enables zeroconf and disables UPnP by default.
- §2.2 (new) — UPnP/SSDP is documented. It ships in hivemind-presence,
  it needs `upnpclient` and `requests`, and it is off by default. The
  spec omitted it entirely.
- §2.3 — GGWave is rewritten as the real three-message enrollment
  (`HMPSWD:<password>` from the server, `HMKEY:<access_key>` from the
  satellite, `HMHOST:<ip>` from the server). The old one-way
  advertisement of connection parameters does not exist.
- §2.4 — Rendezvous is relabeled as not a discovery method. The shipped
  relay is store-and-forward for `INTERCOM` messages between nodes that
  are never online together. The old text had it inverted: the
  condition is temporal, not NAT, and the relay carries message
  content, not connection details. `HiveMessageType.RENDEZVOUS` has no
  handler in the reference server.
- §3 — carved out GGWave from the no-secrets rule instead of
  contradicting §2.3. Proximity pairing deliberately sends the site
  password and the access key over the air. Deployments SHOULD confine
  pairing to a controlled space and SHOULD rotate the pairing password
  after enrollment.
- §4, See also — corrected the references that named beacon or implied
  a discovery role for rendezvous.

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
