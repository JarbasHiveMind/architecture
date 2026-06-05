# Glossary

Terms used across the HiveMind specifications. A spec citation points to
the document where the term is defined or principally used.

- **Mesh** — the network of HiveMind nodes as a whole (HIVEMIND-NODE-1).
- **Node** — any participant connected to the mesh (HIVEMIND-NODE-1 §2).
- **Hub** — a node that accepts connections and routes for the nodes
  below it; a node in a Mind or Master-Mind role (HIVEMIND-NODE-1 §2).
- **Satellite** — a leaf node, typically a Terminal, that connects to a
  hub and does not route for others (HIVEMIND-NODE-1 §2).
- **Mind** — a node that listens for connections and provides the
  answering backend (HIVEMIND-NODE-1 §2).
- **Terminal** — a user-facing endpoint that connects to a Mind and
  does not accept connections (HIVEMIND-NODE-1 §2).
- **Bridge (node role)** — a node that connects an external service
  into the mesh (HIVEMIND-NODE-1 §2). Distinct from the **Layer-2
  bridge** role of a hub in HIVEMIND-BRIDGE-1.
- **Relay node** — a hub that also connects upstream to another hub,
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
- **Protocol version** — the negotiated capability level (0/1/2) of a
  connection (HIVEMIND-WIRE-1 §2).
- **Node identity** — a node's long-lived name plus asymmetric key pair
  (HIVEMIND-CRYPTO-1 §2).
- **Handshake** — the unencrypted exchange that authenticates peers and
  derives a session key (HIVEMIND-CRYPTO-1 §3).
- **Session key** — the ephemeral symmetric key encrypting a
  connection's traffic (HIVEMIND-CRYPTO-1 §4).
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
- **Answering backend (agent)** — the component a hub delegates an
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
  and hub (HIVEMIND-AUDIO-1 §6).
- **Capability fact** — a named, optional assertion of what a node can do
  (HIVEMIND-CAP-1 §3).
- **Deployment default** — the conservative assumption a hub makes about
  an un-advertised capability (HIVEMIND-CAP-1 §4).
