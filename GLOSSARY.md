# Glossary

Terms used across the HiveMind specifications. A spec citation points to
the document where the term is defined or principally used.

- **Mesh** — the network of HiveMind nodes as a whole (HIVEMIND-NODE-1).
- **Node** — any participant connected to the mesh (HIVEMIND-NODE-1 §2).
- **Server** — a node that accepts connections and routes for the nodes
  below it; a node in a Mind or Master-Mind role (HIVEMIND-NODE-1 §2).
- **Hub** — legacy name for the **Server** role; not used by the
  specifications.
- **Satellite** — a leaf node, typically a Terminal, that connects to a
  server and does not route for others (HIVEMIND-NODE-1 §2).
- **Mind** — a node that listens for connections and provides the
  answering backend (HIVEMIND-NODE-1 §2).
- **Terminal** — a user-facing endpoint that connects to a Mind and
  does not accept connections (HIVEMIND-NODE-1 §2).
- **Bridge (node role)** — a node that connects an external service
  into the mesh (HIVEMIND-NODE-1 §2). Distinct from the **Layer-2
  bridge** role of a server in HIVEMIND-BRIDGE-1.
- **Relay node** — a server that also connects upstream to another server,
  forwarding between tiers (HIVEMIND-NODE-1 §3.3).
- **Upstream / downstream** — directions relative to mesh authority:
  upstream toward the Master Mind, downstream toward Terminals
  (HIVEMIND-NODE-1 §3.1).
- **HiveMessage** — the envelope exchanged between nodes:
  `msg_type` + `payload` + optional `context` (HIVEMIND-MSG-1 §2).
- **Message type** — a value from the closed registry that fixes a
  message's routing intent (HIVEMIND-MSG-1 §3).
- **Route** — the ordered list of nodes a message has traversed, used
  for loop prevention (HIVEMIND-MSG-1 §5, HIVEMIND-NODE-1 §3.4).
- **INTERCOM** — a peer-addressed message, end-to-end encrypted and
  opaque to relays (HIVEMIND-MSG-1 §3, HIVEMIND-CRYPTO-1 §5).
- **Binary payload tag** — the 4-bit handling instruction attached to a
  `BINARY` message (HIVEMIND-WIRE-1 §5).
- **Protocol version** — the negotiated capability level (0–3) of a
  connection (HIVEMIND-WIRE-1 §2).
- **Node identity** — a node's long-lived name plus asymmetric key
  pair(s), including its Noise static X25519 key at protocol version 3
  (HIVEMIND-CRYPTO-1 §2).
- **Handshake** — the exchange that authenticates peers and derives a
  session key: the legacy cleartext exchange at protocol versions 1–2,
  the Noise handshake at version 3 (HIVEMIND-CRYPTO-1 §3).
- **Noise handshake** — the protocol-version-3 authenticated key
  agreement, built on the Noise Protocol Framework patterns
  `XXpsk2`/`KKpsk0` (HIVEMIND-CRYPTO-1 §3.4).
- **PSK** — the 32-byte pre-shared key slot of the Noise handshake,
  carrying the shared site password or a KDF image of it
  (HIVEMIND-CRYPTO-1 §3.4.4).
- **Prologue** — the pre-handshake bytes (the server's cleartext
  `HELLO` and parameter `HANDSHAKE`) bound into the Noise handshake so
  negotiation tampering aborts it (HIVEMIND-CRYPTO-1 §3.4.3).
- **TOFU-then-pin** — trusting a peer's static key on first
  authenticated contact and requiring it to match on every subsequent
  handshake (HIVEMIND-CRYPTO-1 §3.4.5).
- **Session key** — the ephemeral symmetric key (or, at protocol
  version 3, the pair of Noise transport `CipherState`s) encrypting a
  connection's traffic (HIVEMIND-CRYPTO-1 §4, §3.4.5).
- **Beacon** — the default zero-dependency UDP-broadcast discovery
  method (HIVEMIND-DISCOVERY-1 §2.1).
- **Rendezvous** — a dead-drop exchange through a third node when peers
  cannot connect directly (HIVEMIND-DISCOVERY-1 §2.4).
- **Admission chain** — the ordered sequence of policies every inbound
  message crosses (HIVEMIND-POLICY-1 §2).
- **Verdict** — a policy's result: allow (optionally with mutations) or
  deny (HIVEMIND-POLICY-1 §3).
- **Mutation** — a typed change a policy applies to a message before
  downstream policies and the backend see it (HIVEMIND-POLICY-1 §3).
- **Deny code** — a stable, machine-readable identifier on a denial
  (HIVEMIND-POLICY-1 §6).
- **Message-type gate** — the always-first, non-removable per-client
  allowed-types whitelist (HIVEMIND-POLICY-1 §4).
- **Allowed-types whitelist** — a client's Layer-2 admission set; not a
  Layer-1 session field (HIVEMIND-POLICY-1 §4, HIVEMIND-BRIDGE-1 §5).
- **Fail-closed** — the rule that any error in admission becomes a deny
  (HIVEMIND-POLICY-1 §5).
- **Layer 1 / Layer 2** — the voice OS (utterance handling, session)
  versus HiveMind (identity, admission, mesh) (HIVEMIND-BRIDGE-1 §2).
- **Session fidelity** — preserving the Layer-1 session object intact
  across the bridge (HIVEMIND-BRIDGE-1 §4).
- **Answering backend (agent)** — the component a server delegates an
  admitted message to so it is acted on or answered (HIVEMIND-AGENT-1 §2).
- **Bus mode / query mode** — the two ways a backend services a message:
  acting on a `BUS` payload vs. streaming a natural-language answer
  (HIVEMIND-AGENT-1 §2).
- **Response isolation** — the rule that a backend's response reaches
  only the peer its `destination` names (HIVEMIND-AGENT-1 §3).
- **Completion control message** — `hive.query.complete`, the `BUS`
  message marking the end of a streamed answer (HIVEMIND-AGENT-1 §4.2).
- **Decline** — a backend's signal that it cannot answer, distinct from
  an empty answer, triggering escalation (HIVEMIND-AGENT-1 §5).
- **Transport binding** — a carrier that moves frames between nodes
  (WebSocket, HTTP, MQTT, Usenet) under the transport contract
  (HIVEMIND-TRANSPORT-1 §2).
- **Opacity (transport)** — a transport never inspecting or rewriting the
  frames it carries (HIVEMIND-TRANSPORT-1 §2).
- **Raw audio** — continuous uncompressed PCM (default 16 kHz, 16-bit,
  mono) carried by `RAW_AUDIO` (HIVEMIND-AUDIO-1 §2).
- **STT request modes** — `STT_AUDIO_TRANSCRIBE` (transcript only) vs.
  `STT_AUDIO_HANDLE` (transcribe and act) (HIVEMIND-AUDIO-1 §3).
- **Processing split** — where audio handling divides between satellite
  and server (HIVEMIND-AUDIO-1 §6).
