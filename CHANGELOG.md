# Changelog

The specifications are **provisional**: every specification is
**Version 1**, and the entries below record the evolution of those
Version 1 drafts rather than transitions between frozen versions. The
per-document `### N` subheadings are historical draft milestones, not
released versions — independent versioning and compatibility classes
begin when the human review is complete.

## HIVEMIND-MSG-1 — HiveMessage Envelope and Message Types

### 14

- §4 — the closed set of permitted changes names the changes of
  **HIVEMIND-BRIDGE-1 §4.2**.

### 13

- §3 — a message that cannot be read as a HiveMessage is handled by
  stage. After `Split()` the node drops the message and keeps the
  connection; before `Split()`, where only `HANDSHAKE` and `HELLO` are
  accepted, the frame closes the connection. A transport message that
  fails authentication or is not a Noise transport message, and a
  malformed segment sequence, stay fatal transport errors. §3 said a
  node "MUST NOT reject the connection" over a payload it does not
  understand while §4 said it "MUST reject" a malformed `HANDSHAKE` or
  `HELLO`, and neither said whether rejecting a message closed the
  connection. One bad message on an established session took a
  satellite off the mesh.
- §4, §6 — a malformed `HANDSHAKE` or `HELLO` closes the connection.
  "Reject" applied to any other type rejects the message only; of the
  §4 rejections, only this one closes the connection.

### 12

- §4 — the exception to "a node **MUST NOT** inspect or rewrite the inner
  payload" is stated as a closed set, and names the BRIDGE-1 §3.1 and §3.2
  identity stamp and the §4 session translation beside the POLICY-1
  mutations. A reader of §4 alone could not tell that the boundary stamps
  the context.
- §5 — `source_peer` and the Layer-1 `source` are stated to carry the same
  minted peer identity on a message that crosses into Layer-1.
- §5.2 — the cross-reference points at BRIDGE-1 §3.1 and §3.2, and names
  what they give the server: sole authority over the Layer-1 `source`,
  `peer` and `destination` keys.

### 11

- §3 — the `HELLO` registry row names the server's **second** `HELLO`.
  The server sends one unencrypted on connect and one encrypted after
  `Split()`, to confirm the session (**HIVEMIND-CRYPTO-1 §3.3** step 8).
  The row described a single cleartext server frame, so a reader of the
  registry alone would implement one.
- §4 — the `HANDSHAKE`, `HELLO`, and `PING` payload is stated to be a
  JSON object, and "empty" is fixed as the empty object `{}`. The text
  said the payload "carries only the control fields" and "MAY be
  empty", named a mapping for `PING` only, and fixed no JSON type for
  the other two, so a receiver could read `null`, `[]` or `1` as an
  empty payload and accept it. A receiver **MUST** reject a `HANDSHAKE`
  or `HELLO` whose payload is not an object and **MUST NOT** repair it
  to `{}`: CRYPTO-1 §3.3 makes the payload bytes of the two cleartext
  messages prologue input, and a receiver that derives its prologue
  from a repaired payload aborts the handshake on its side only, with
  no tampering to report. The reference emitter (hivemind-bus-client) already
  writes `{}` for an absent payload and never writes another type, so
  no sender changes. The reference receiver accepted `null`, an array
  and a number. hivemind-esp32-client#15 rejects them. This entry
  settles which one conforms.
- §2 — the `payload` row of the envelope table said "May be empty for
  control types such as `PING`", which the new §4 narrows: empty means
  the empty object and nothing else. The row now says so, so the two
  sections cannot be read against each other. An ABSENT `payload` needs
  no new sentence: the same row marks the field required.
- §2, §4 — a `PING` frame **MAY** omit the `payload` key, and a
  receiver reads the absent key as `{}`. §2 marked `payload` required
  for every type, so the table refused a frame the reference receiver
  accepts: hivemind-websocket-client#290 refuses an absent key for
  `HANDSHAKE` and `HELLO` only. A `PING` frame is the whole message,
  and it has nothing to put in a payload. The §2 row now names the one
  exception, and §4 states the rule and keeps the refusal for the two
  cleartext types.
- §4 — the `PING` payload fields are split into required and optional.
  The text said the payload **MAY** be `{}` and, one sentence later,
  that it carries `flood_id`, `peer`, `site_id`, and `timestamp`, so
  the two readings could not both hold. The reference receiver builds
  its topology view from `flood_id` and `peer`, ignores a `PING` that
  has neither, and answers no such `PING`; it reads `site_id` and
  `timestamp` as optional metadata and refuses nothing for their
  absence. §4 now says which fields are required when present.
- §4, §6 — the empty-payload rule is restated as a check on the
  **container**, and the limit on it is written down. The first
  wording disqualified `{}` for a `BUS` by citing the `type` a
  Layer-1 message requires (OVOS-MSG-1 §2). That is the schema audit
  HIVEMIND-BRIDGE-1 §2 forbids a server to perform: it requires the
  Layer-1 payload of a `BUS` to be treated as opaque except for the
  boundary operations that specification authorizes. The verdict is
  unchanged, and the reason is now the one a node may use: `{}`
  carries nothing, so it is not an envelope of either kind, which is
  decidable without reading a field. §4 adds that this container check
  is the only one a node makes on a `BUS` or `SHARED_BUS` payload,
  that Layer-1 conformance is owed where the bridge injects, and that
  the five routing types are different because their nested envelope
  is a HiveMessage this specification owns. §6 gains the matching
  **MUST NOT**.
- §4, §6 — an empty payload is malformed for the seven types whose
  payload **is** another envelope. §4 said the payload of a `BUS` or a
  `SHARED_BUS` "is a single Layer-1 bus message" and the payload of a
  routing type "is itself a HiveMessage", and said nothing about
  whether `{}` satisfies that. It does not: a Layer-1 message requires
  `type` (OVOS-MSG-1 §2) and a HiveMessage requires `msg_type` (§2),
  and `{}` has neither. The reference client admitted such a frame and
  raised in a later reader, `KeyError` for the two bus types and
  `TypeError` for the five routing types, which is the same defect
  shape as an absent payload one step further in. §2's "May be empty
  for control types" already scoped emptiness to the control types,
  and §4 now says so where the per-type forms are read. No new
  requirement: both `type` and `msg_type` were already required.
- §4 — the `INTERCOM` entry is corrected. It said the payload is a
  signed ciphertext that a forwarding node treats as "opaque bytes".
  The payload is a JSON **object** that carries the ciphertext and the
  signature, not a byte string, and the reference reader keeps it as a
  mapping. "Opaque" is kept, because that is what HIVEMIND-CRYPTO-1 §4
  requires of a forwarder, and it now says what opaque means here: route
  by the envelope metadata and do not decrypt, read into, or rewrite
  the object. The key names inside the object stay with
  HIVEMIND-CRYPTO-1, which owns the end-to-end layer, and this section
  says so rather than naming them twice.
- §4 — `INTERCOM` and `RENDEZVOUS` gain a payload shape. §4 gave one
  to every other registry type and named neither of these, so a
  receiver had nothing to check them against, and the reference client
  reads an absent payload on both as `{}`. An `INTERCOM` payload is a
  signed ciphertext, opaque to a forwarding node, and never absent or
  empty: HIVEMIND-CRYPTO-1 §4 already requires a node to refuse any
  form that is not a signed ciphertext, and an empty payload carries no
  origin proof. A `RENDEZVOUS` payload is a JSON object carrying
  `status`, `reason` on an error, and `mailbox_node`, which names the
  answering node and is `null` where that node has no identity yet.
- §3 — the `RENDEZVOUS` row no longer says "Reserved". The type is
  implemented: a node without a mailbox answers
  `not_a_rendezvous_node` rather than dropping the frame, so a peer can
  fail over. The row says what the type does and points at §4.
- §6 — the "A node **MUST**" and "A node **MUST NOT**" lists gain the
  matching bullets.
- §4 — the payload rules are given their subject. "Carried opaquely"
  in the `BUS` entry named no party, and §4's one inspection **MUST
  NOT** governs a wrapped routing message, so a reader looking for
  who may examine a `BUS` payload found an adjective and a rule about
  another type. Two lanes read the section on one day and asked
  whether the word reached an originating encoder. It does not: the
  opacity rules bind a node that receives, carries, or forwards, and
  the normative force behind them is HIVEMIND-BRIDGE-1 §2, which binds
  a **server**. §4 now says so, and adds that this specification does
  not constrain what a node declines to originate, because a
  sender-side refusal removes no message another node was entitled to
  receive. No new requirement and no wire change: the sentence names
  the parties the existing rules already bound.

### 10

- §5 — the `target_site_id` rule is stated as governing **routed**
  messages only. A node **MUST** ignore the key on a directly
  addressed `BUS` or `INTERCOM` frame and deliver the frame normally.
  §4 fixes "inner message" as the nested envelope of a routing type,
  while §1 uses the same phrase for the payload of a direct frame, so
  two readings of the delivery rule were constructible and an
  implementer could not conform by reading. There is no refusal on the
  direct path, so nothing reports one.
- §6 — the "A node **MUST**" list names the same rule for a directly
  addressed `BUS` or `INTERCOM` frame.

### 9

- §5 — the text now states what a node does when `target_site_id` is
  not set on a `BROADCAST`, `PROPAGATE`, or `ESCALATE`. The node relays
  the envelope, and it **MUST NOT** deliver the inner `BUS` message to
  its bus. An unset key does not mean "every site". This records the
  behaviour of hivemind-core and hivemind-websocket-client. The wire does not
  change. A sender reaches a bus with the site, or with a direct `BUS`
  frame addressed in `target_peers`. `target_peers` on a routing
  envelope does not cause delivery.
- §6 — the **MUST NOT** list gains the matching bullet.

### 8

- §5 — a site identifier is stated to be self-declared and a **routing
  key**, not an authorisation boundary. A server **MUST NOT** select
  the recipient of a `BUS` message by it. A `BUS` message for one peer
  is addressed through `target_peers`. Site targeting gives no
  confidentiality.
- §6 — the **MUST NOT** list gains the matching bullet.

### 7

- §3 — the `THIRDPRTY` type is **removed** from the registry. No node,
  bridge or plugin produced it. The paragraph that made it the
  extension point now states the general rule instead: a node forwards
  or ignores a payload it does not understand, and does not reject the
  connection or stop its handler over it. An application extension goes
  in the payload of an existing type.
- §6 — the **MUST NOT** bullet about an unrecognized `THIRDPRTY`
  payload now covers any payload a node does not understand.

### 6

- §3, §5.1 — "relays" as a name for a kind of node is **removed** in
  favour of the nodes that forward a message. Wording only.

### 5

- §5 — the `destination` key is **deleted**. It was fiction: no such
  field exists on the envelope, and responses are routed by the
  correlation metadata of §5.2 plus a walk back over `route`.
- §5 — `target_site_id` is documented: site-targeted delivery for
  `BROADCAST`, `PROPAGATE`, and `ESCALATE`. It restricts delivery, not
  travel, is read off the outer envelope, and **MUST** be copied onto
  any new envelope built while relaying.
- §5.1 (new) — the wire carries **two kinds of route hop**, not one:
  a return-path hop keyed on the per-connection peer, and a
  node-identity hop keyed on the node public key. Loop suppression
  reads only the second. The response walk-back resolves only the
  first. The identifier spaces **MUST NOT** overlap. An implementation
  following the previous single-hop description emitted routes the
  mesh could not walk back. `hop.targets` is documented, as
  provenance a receiver **MUST NOT** route on.
- §5.2 (new) — the `QUERY`/`CASCADE` correlation metadata is specified:
  `query_id`, `originator_peer`, `responder_peer`, and `is_response`,
  with the answer-routing order (direct originator, then the most
  recent resolvable return-path hop).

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

### 10

- §4.1 — a receiver **MUST** reject a frame whose metadata block is not
  a valid UTF-8 JSON object after decompression. The condition was
  stated without a consequence, where §4.2 and §7 each pair "malformed"
  with an explicit reject. §8 gains the matching conformance bullet so
  the duty is testable.
- §4.1 — the citation for that condition pointed at §4.2, which assigns
  the 5-bit message-type codes and whose malformed rule covers an
  unassigned code. No section states a general rejection rule, so the
  pointer is removed and the sentence carries its own duty.

### 9

- §4.1 — the **metadata-block encoding** is now specified. The block was
  defined only as a length-prefixed byte sequence, leaving its internal
  encoding unstated; two conformant implementations could produce
  incompatible bytes for the same message. It is now a UTF-8 JSON object
  (`metadata_len` counts the on-wire, post-compression bytes). The
  canonical empty form is `{}`, which a sender SHOULD emit and MAY replace
  with a zero-length block; a receiver MUST accept both, and a block that
  is not valid UTF-8 JSON is a malformed frame. Unknown members are
  ignored, never rejected. Surfaced by the HIVEMIND-WIRE-1 conformance
  runner (hivemind-spec-tools).

### 8

- §2 — the connection protocol-version ladder (versions 0–3) is
  **collapsed**. The lower versions carried the cleartext, pre-shared-key,
  and password crypto modes that CRYPTO-1 removed, so there is no longer a
  numeric connection or crypto version and no version floor to negotiate.
  The section is retitled *Connection and capability negotiation*: every
  connection runs the mandatory Noise handshake (CRYPTO-1 §3), and what a
  connection may carry — the text encoding (§3) and whether binary framing
  (§4) is available — is settled by **capability negotiation** in that
  handshake, not by a version. A node sends only the encodings and frame
  kinds the peer advertised.
- §2, §4.1 — the per-frame **frame-format version** byte is kept and
  restated as a **separate axis** from the connection: it versions the
  binary frame layout, not the handshake. The frame bit-layout,
  message-type table, payload tags, and compression are unchanged.
- §1, §4, §7 — scope, the binary-frame preamble, and the conformance
  lists are rephrased from "version 2 or higher" / "sub-version-2" to the
  capability-negotiation and mandatory-handshake terms.

### 7

- §4.2 — code **11** (`THIRDPRTY`) leaves the table with the type. The
  code stays **reserved**: a revision **MUST NOT** give it to another
  type, and a new type takes the next free code from **13**.
- §4.2 — a receiver rejects a frame carrying code 11 as malformed, the
  same as any other unassigned code.

### 6

- §4.1 — the metadata block is capped at **255 bytes** by the 8-bit
  metadata-length field. A hard limit of the frame layout, previously
  undocumented.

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

### 14

- §5 — the conformance list says the prologue holds the canonical JSON
  of the `HELLO` and `HANDSHAKE` payloads and the selected protocol
  name, as §3.3 states. It said "exact bytes". The appendix reference
  table changes to match.
- The glossary entry for PSK and the TLS entry in the divergences
  appendix say per-client password. They said site password. The
  wire does not change.

### 13

- §3.2 — `KKpsk0` is the reconnection default. After the first
  `XXpsk2` handshake pins the server key, a node **SHOULD** select
  `KKpsk0` on every later connection. It selects `XXpsk2` only with no
  pin, after a pin reset, or when the server does not advertise
  `KKpsk0`. Support for `KKpsk0` changes from **MAY** to **SHOULD**.
- §3.2 — a server **MUST NOT** advertise `KKpsk0` to a node whose key
  it has not pinned. A node **MAY** make one `XXpsk2` attempt after a
  failed `KKpsk0`, and that attempt enforces the pin.
- §3.5 — a pin reset is a user or operator action. A node **MUST NOT**
  reset a pin by itself. §3.5 did not define a pin reset.
- §5 — the conformance lists gain these rules and a **SHOULD** list.
  No message type and no field changes.

### 12

- §2, §3.4 — the security claim states the offline guess plainly. Under
  `XXpsk2`, an active initiator that knows a valid access key can test
  password guesses offline against message 2. Only a passive observer
  gets nothing to attack offline.
- §3.4 — a password **MUST** have enough entropy to resist offline
  guessing at the argon2id cost, and a generated password **MUST** have
  at least 64 bits of entropy. A server **MUST** rate-limit failed
  handshakes per access key and per source IP address, and **MUST**
  refuse before it sends message 2. The rate limit was a **SHOULD**.
- §3.2, §3.4 — the PSK is the per-client password that the access key
  selects, not a shared site password. This matches the implementation.
- §3.3 — the prologue holds the canonical JSON of each parsed payload:
  sorted keys, the separators `","` and `":"`, UTF-8. It does not hold
  the received envelope bytes, because the seven text encodings
  re-encode one payload. This matches the implementation.
- Appendix — the stale `crypto_required` divergence is removed. §3.5
  makes `crypto_required` always true.

### 11

- §3.3 — the connection sequence gains **step 8**: the server sends a
  confirming `HELLO` as its first Noise transport message, on every
  completed handshake and under both patterns. It repeats the step-1
  payload, `pubkey` included, so a client that cannot tell the two
  frames apart does not lose the server key. Its value is that it
  decrypts. A node **MUST NOT** present a
  session, report itself connected, or send any further message until
  step 8 decrypts, and **MUST** report a failed handshake when the
  connection closes or a bounded wait expires first. In `XXpsk2` the
  node sends the last handshake message, so its own `Split()` proves
  only that the node finished. The server can still fail step 5 on a
  pinned-key contradiction or a failed AEAD decryption, and the node
  then shows a session the server has rejected. A node **MUST NOT**
  take identity from a `HELLO` received after `Split()`, and **MUST**
  abort when step 8 contradicts step 1. On a binding with no server
  push the wait bound is counted in poll attempts, never in elapsed
  time. This is a **wire change**: it adds one frame to the sequence,
  and **HIVEMIND-MSG-1 §3** carries the matching registry row.
- §5 — the **MUST** list carries the server's obligation to send step 8
  and the node's obligation to wait for it. The **MUST NOT** list
  forbids treating `Split()` as proof of admission.

### 10

- §2 — a node is one application acting as a peer. Each application
  **MUST** hold its own identity; two applications on one host under
  one user **MUST NOT** present the same identifier or static key
  pair; an identity store **MUST** default to a per-application
  location keyed on a name the application supplies. Sharing is an
  explicit provisioning choice.
- §3 — the `min_protocol_version`/`max_protocol_version` floor and
  advertisement, retained in draft 9 pending the WIRE-1 §2 decision, are
  **removed**. With the version ladder collapsed (WIRE-1 §2) there is no
  version to floor: the Noise handshake is mandatory on every connection,
  and a server rejects any peer that cannot complete it, with no cleartext
  or legacy fallback.
- §3.3 — the parameter `HANDSHAKE` (step 2) no longer advertises
  `min_protocol_version`/`max_protocol_version`; it advertises the Noise
  patterns and suites, the offered `encodings`, and the `binarize`
  capability. The prologue binding drops the version bounds and keeps the
  offered pattern/suite/`encodings` lists.
- §5 — the conformance floor bullet is replaced by the requirement to run
  the mandatory handshake on every connection and reject any peer that
  cannot complete it.

### 9

- §3 — the Noise handshake is the **sole** key exchange. The legacy
  cleartext handshake of the former §3.1–§3.3 is removed: both its
  authentication modes (the salted-hash password verifier with
  PBKDF2-derived session key, and the provisional asymmetric
  public-key mode) and the "skip the handshake with an out-of-band
  pre-shared key" shortcut are gone. Every node holds a static X25519
  key and completes the Noise exchange; there is no fallback and no
  alternative key derivation.
- §3 — the two-generation model and the version-1/2 negotiation and
  fallback language are removed. The handshake requires the protocol
  version that carries it; the `min_protocol_version` floor rule is
  retained, phrased without the version-2 example.
- §2, §3 — the former §3.4 Noise subsections are promoted to §3.1–§3.6
  and the Noise content is stated directly as the mechanism rather than
  as a replacement for a legacy one.
- §3.5 — the former standalone session-encryption section (§4, the
  fresh-random-IV AEAD construction) and its replay subsection (§4.1)
  are removed. The Noise transport `CipherState`s are the session
  layer, carrying the AEAD-tag and always-encrypted requirements the
  old §4 held.
- §4 — the `INTERCOM` end-to-end layer (former §5) and §5 conformance
  (former §6) are renumbered; conformance folds the former
  version-3-additional list into the single `MUST` list.

### 8

- §1, §5 — "relay node" is **removed**. An `INTERCOM` payload is
  opaque to any node that forwards it, whether or not that node has an
  upstream. Wording only.

### 7

- §3.4 — status corrected from **Provisional** to **Draft**: the
  protocol-version-3 Noise handshake is implemented on both sides and
  tested. The claim that it was specified ahead of an implementation
  was false.
- §3.4.6 — the HMAC challenge-response admission mode is **deleted**.
  Nothing emits, reads, or computes it, and as a **MAY** it was
  optional fiction that a second implementer could have built against.
- §3.4.6 — the "credential **MUST NOT** appear in a cleartext
  transport artifact" rule is withdrawn, with the matching v3
  conformance bullet and **MUST NOT** bullet. It was mandated by no
  implementation while every shipped node speaks version 3, so no node
  was conformant. The access key is a semi-public identifier, not a
  secret. The exposure (linkability) is named instead, and in-channel
  presentation is left as a non-normative direction for a later
  version.
- §3.1 step 5, §3.4.3 step 7 — the encrypted `HELLO` carries the
  session identifier **the peer chose**, consistent with
  BRIDGE-1 §4.
- §5 — the "a future revision **MAY** move `INTERCOM` key agreement
  onto Noise" sentence is demoted to plain prose. An RFC-2119 keyword
  cannot bind a hypothetical document.

### 6

- §5 — no normative change. The trust-anchor store of a conforming
  implementation is a runtime matter, and the known in-memory pin store
  is recorded in `appendix/divergences.md` instead of in the spec body.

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

### 10

- §4.1 (new), §1, §7 — an HTTP request after the handshake carries a
  **session proof** in the `proof` query parameter: a counter and an
  HMAC-SHA256 under a key that both sides derive from the Noise session.
  §4 tied a request to a session with the access key only, which is an
  identifier. Any party that knew it could empty the queue of a peer,
  end its session, or break it with a frame that fails to decrypt. A
  node refuses with status 401 and leaves the session as it is. A peer
  that never sends a proof can stay served, so deployed peers keep
  working. Session open needs no proof and replaces a session that is not
  in use, so a peer that lost its session can return.
- §4 — the request paths, body fields and answers are stated, because
  the proof covers the path and the body.

### 9

- §2.2 (new) — a credential record **MAY** carry a **concurrency
  limit**, the number of connections that credential may hold open at
  one time. The limit lives on the credential record, beside the
  origination permissions and the allowed-types whitelist, so an
  operator sets it per client. No limit means unbounded, and zero
  suspends the client. Enforcement is a **per-binding obligation**, not
  a term of the §2 contract: a binding states what it counts and how it
  refuses, and a limit binds nothing on a binding that says nothing.
  The count is **derived from live connection state**, never a kept
  counter, so a close, a sweep or a session expiry releases it with no
  disconnect signal. A binding that keys its per-peer state on the
  credential alone holds at most one live connection per credential: it
  honours zero and one and claims no more. A connection over the limit
  is **refused** and the open ones stay open, because the holder of a
  credential could otherwise evict the satellite that is using it. The
  refusal precedes the chain, so it is not a chain denial and does not
  take the **HIVEMIND-POLICY-1 §6** shape. It is retryable, so its
  signal **MUST** differ from a credential refusal: the reason string
  `connection_limit`, close code **1013** on WebSocket (never 1008,
  which that binding already sends for an invalid credential and a
  malformed message), status **429** on HTTP (never 403), and a named
  distinct signal on any other binding. The wire does not change.
- §1, §3, §4, §7 — the scope list names §2.1 and §2.2; the WebSocket and
  HTTP bindings each state what they count and how they refuse; the
  conformance lists carry the per-binding obligation, the derived count,
  the distinct signal, and the two prohibitions.

### 8

- §4 — the HTTP polling binding carries the access key on every
  request as the `authorization` query parameter, the §3 value, with
  the same recording caution. No header or body field carries it.
- §4 — "a public relay" is restated as a publicly reachable node.
  Wording only.

### 7

- §2, §3 — the version-3 in-channel credential rule is removed, so
  TRANSPORT-1 and CRYPTO-1 §6 agree. Credential carriage is
  binding-specific at every version. The exposure a URL or topic
  record leaves is named — which nodes exist and when they connected —
  and nothing about it is mandated.

### 6

- §5, §7 — the MQTT credential prohibition is **withdrawn**. The rule
  rested on treating the access key as a secret. It is a semi-public,
  username-like identifier, so its presence in a topic name, in broker
  access-control configuration, or in a broker log is not an exposure.
  The rule was also inconsistent: the same identifier in a WebSocket
  URL query string on the same protocol version needs no mitigation for
  conformance. §5 returns to the permissive **MAY** to obscure
  satellite identifiers where the broker is not trusted with metadata,
  and §7 returns to the QoS-1 and last-will requirements alone.
- §2, §3 — the implementation-status notes are removed from the
  normative text and recorded in `appendix/divergences.md`, per the
  repository's convention that a spec body carries no dates, no
  history, and no implementation names. §2 keeps a one-line statement
  that no implementation of the version-3 credential rule is known.
- §3 — the TLS point is kept and stated without implementation
  internals: TLS mitigates the URL-credential exposure only when the
  client verifies the certificate, and a link that accepts an
  unverified certificate is encrypted but unauthenticated.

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

### 6

- §4 — the "a server **SHOULD NOT** send `TTS_AUDIO` to a peer it
  knows has no audio output" rule is **deleted**. Nothing on the wire
  conveys audio capability and capability advertisement was withdrawn,
  so the rule rested on knowledge no server has.
- §2, §6 — one word per job, used in both places: **silence gating**
  for dropping non-speech audio, **utterance endpointing** for cutting
  the stream into utterances. §6's table previously assigned "VAD" to
  the satellite while §2 gave endpointing to the server, which read as
  a contradiction.

### 5

- §2 — the implementation-status note is removed from the normative
  text and recorded in `appendix/divergences.md`. The format-rejection
  requirement is unchanged.

### 4

- §1, §7 — the conformance section is scoped. Servicing audio payloads
  is optional: audio support is a separate component, core ships a
  log-and-drop stub, and a default deployment therefore failed all
  seven MUSTs by construction. The heading now binds only an
  implementation that services audio `BINARY` payloads, and a server
  that does not **MUST** ignore or reject them.
- §2, §6, §7 — the transport MUST NOT is demoted to informative
  guidance. "Unfit for real-time delivery where a persistent one is
  available" was unjudgeable, and the receiving component cannot see
  which transport a payload crossed. §6 now names WebSocket as the
  RECOMMENDED carrier for a `RAW_AUDIO` stream and says plainly that
  no conformance rule follows.
- §2 — the format-rejection MUST is kept and carries an
  implementation-status note: the shipped component checks the stated
  format for `RAW_AUDIO` only, and passes an ill-formed STT payload to
  the recognizer.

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

### 12

- §3.3 is removed as a section and **both** its normative duties move into
  §3.2, which is where the delivery rule they qualify already lives. The
  prohibition: the recipient of a response is selected by the `destination`
  and by no other identity, not a shared session namespace, credential or
  site. The diagnostic recommendation: an undelivered response addressed to
  a peer is logged at **WARNING**, naming the `destination` and the session.
  It is a **SHOULD**, because a log level is an operator concern and not
  wire behaviour, and it is kept because shipped code implements it and cites the section for
  it, and because the alternative is a silent drop with the originator out
  of reach. What §3.3 also did, and what does not survive, is restate the
  delivery rule of §3.2 and record a "gap" that the durable session
  namespace of BRIDGE-1 §4 contradicts. A peer identity is per connection by
  design, so a reconnected peer is a new peer.
- §3.2 — the `WARNING` recommendation is stated in terms of a `destination` that
  **fails to resolve**, and how a server tells a response for a peer from a
  Layer-1 message addressed to one of its own components is
  implementation-defined. The earlier wording invited a test that reads the
  shape of a peer identity, which BRIDGE-1 §3.1 leaves undefined.
- §3.2 — the clause names the two neighbouring cases that are **not** an
  undelivered response, because they look alike on the wire: a peer's request
  forwarded onto the Layer-1 bus, which carries that peer's identity and a
  service `destination` and reaches no peer, and a message addressed to a
  component of the server's own stack. A server that logs the first as a loss
  logs every utterance. An earlier draft named only the second, which left
  the flooding case the shipped delivery tests guard against unstated.
- §3.2 — the injected message carries the minted identity in the Layer-1
  `source` **and** `peer` keys, neither taken from the peer
  (**HIVEMIND-BRIDGE-1 §3.1**).
- §3.2 — the outbound wrap **MUST** overwrite `source` with the generic
  node identity, matching BRIDGE-1 §3.3, which is no longer a `MAY`.

### 6

- §3.3 (new) — the disposition of a response whose `destination` names
  no connected peer was unstated. §3.2 already required such a
  response to reach no peer, but said nothing about the trace it
  leaves, and an implementer holding a delayed event for a device that
  reconnected fills the silence by choosing another peer. The server
  now **MUST NOT** select a recipient by a shared session namespace,
  credential or site, **MUST** log the undelivered response at
  **WARNING** with the `destination` and, when the response carries
  one, the session, and **MUST NOT** send an error to another peer in
  the originator's place. No wire behaviour changes: no field, message
  or topic is added. The log is stated as a diagnostic obligation on
  the server rather than a wire conformance point, because no peer can
  observe it.
- §1, §6 — the scope list and the server conformance list carry §3.3.
  The conformance item states the observable half, that the response
  reaches no other peer.
- `appendix/gaps.md` — durable device identity is recorded as a gap.
  A delayed event cannot reach the device that asked for it across a
  reconnect, because the peer identity is per connection and the
  credential is shared by the devices at a site.

### 5

- §3.1, §6 — the implementation-status notes are removed from the
  normative text and recorded in `appendix/divergences.md`. The
  requirements are unchanged.

### 4

- §3.0 (new) — the backend interface is named. §2 and §3 described two
  "modes" and no callable contract, so a reader implementing AGENT-1
  from the text alone would write a class no factory can load. Bus mode
  is not a method: a backend **MUST** expose `get_bus(client)`
  returning the Layer-1 bus connection. Query mode is an optional
  chunk iterator. The decline signal is stated exactly: a first
  yielded item of `None`, or a raised `NotImplementedError`, and a
  server **MUST** accept both.
- §3.1 (new) — backend unavailability was unspecified. When the
  backend is unreachable the server **MUST** return an explicit error
  to the originating peer and **MUST NOT** drop the message. Carries
  an implementation-status note: a bus connection error escapes the
  reference handler after admission has already approved the message.
- §6 — an "An originator **MUST**" block is added for the §5 liveness
  bound. The requirement existed in prose but appeared in no
  conformance list, so no implementation ever picked it up. A note
  records that no shipped client has the watchdog.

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

## HIVEMIND-NODE-1 — Node Roles, Topology and Routing

### 6

- Title, §1, §3.3, §4, §5 and §6 — the "relay node" framing is
  **removed**. There is no separate kind of node: a node either has an
  upstream or it does not, and everything else follows from that. The
  clauses that read "a relay node **MUST** …" now read as rules on any
  node, and §3.3 is retitled "Nested topology". No requirement changes.

### 5

- §3.3 — resolved in favour of the implementation: a relay is **no
  longer** required to run the POLICY-1 admission chain over traffic it
  forwards. That chain gates the boundary into an answering backend,
  and a relayed `ESCALATE` reaches no backend at the relay. What a
  relay does gate is stated plainly: the connection-level origination
  permissions of §4. The trust model is named — a relay vouches for
  its subtree, and the node above gates the relay's own connection.
- §4 — the origination permissions are enumerated: administrative
  standing gates `BROADCAST`, escalation gates `ESCALATE` **and**
  `QUERY`, propagation gates `PROPAGATE` **and** `CASCADE`. A pair
  **MUST NOT** be split, or a node reaches the same peers by asking a
  question instead of sending a statement.

### 4

- §5 — the implementation-status notes are removed from the normative
  text and recorded in `appendix/divergences.md`. The per-originator
  chunk routing and the originator watchdog are unchanged.

### 3

- §4 — removed the claim that `HELLO` announcements travel the
  `ESCALATE` path. No implementation has ever relayed a `HELLO`: it is
  a single-hop session and identity exchange in both directions. §4
  now says presence is announced by `PING`, and a node **MUST NOT**
  relay a `HELLO`.
- §4 — the `BROADCAST` definition no longer contradicts the relay
  topology of §3.3. "Not re-broadcast by recipients" made a nested
  topology impossible. A satellite **MUST NOT** re-broadcast, and a
  relay node **MUST** fan the message out to its own directly
  connected downstream nodes exactly once.
- §3.4, §6 — loop suppression is narrowed from "every node that
  forwards a routing message" to the flooding types `PROPAGATE`,
  `ESCALATE`, `CASCADE`, and `PING`. `BROADCAST` is excluded, and §3.4
  says why: §4 defines it as one-hop and non-recursive, so it cannot
  loop.
- §2, §6 — the role table is demoted to descriptive prose. The role
  enum is assigned once as a default, is never read or branched on,
  and is carried in no wire field, so "a node **MUST** present a role
  consistent with its behaviour" is undecidable. The MUST/MUST NOT and
  the two matching conformance bullets are removed. The table also
  gains the seventh role the code has and the spec omitted,
  **Fakecroft**.
- §4 — the hop-count ceiling SHOULD is restated in terms of `route`
  length. There is no hop-count field in the envelope, so the old
  wording was unimplementable by any deployment.
- §4 — per-client routing permissions are documented for the first
  time. A node **MAY** restrict which routing types a downstream node
  originates. These are connection-level checks applied before the
  POLICY-1 chain, and a violation **MAY** terminate the connection
  instead of returning a denial. The shipped server already does this
  and neither spec mentioned it.
- §5.2, §5.5 — both requirements are kept and carry
  implementation-status notes. A reference relay fans query answer
  chunks to every downstream node instead of the originator, and no
  shipped client has the originator watchdog.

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

### 6

- §2.4 — "the relay" is named as what it is, a rendezvous node.
  Wording only.

### 5

- §4 — resolved against CRYPTO-1 §3.3, in favour of the
  implementation: the "authenticate every discovered server through the
  handshake" rule now carries the pre-shared-key carve-out for
  version-0 to -2 links. Discovery never supplies such a key, so the
  exemption gives an attacker on the local network nothing.

### 4

- §2.1, §2.2, §2.4 — the corrected method descriptions are kept and the
  draft archaeology is removed. The named archived UDP-broadcast
  project, the package list for the SSDP method, and the paragraph that
  quoted an earlier draft in order to correct it are all gone. §2.4
  states directly what a rendezvous node is: a store-and-forward relay
  for `INTERCOM`, not a discovery method.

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

### 10

- §4, §4.1, §7 — a server does not deny a message because its session
  names the reserved id. The server translates the session
  (**HIVEMIND-BRIDGE-1 §4**). The reserved-session gate is removed, and
  the message-type gate is the one mandatory gate.
- §2 — the administrative flag carries two privileges: to originate a
  `BROADCAST`, and to reach the orchestrator's own sessions by name. The
  allow branch of the reserved-session gate is removed with the gate.
- §6 — the codes `session_id_default_forbidden`,
  `session_field_forbidden` and `persona_id_substituted` are removed.
  A server enforces a permission by changing the session or the message
  context, and it is not required to
  report the change. It does not check a `persona_id`
  (**HIVEMIND-BRIDGE-1 §4.2**).
- Compatibility: a client that handles the removed codes needs no
  change. A policy that denies the reserved id does not satisfy §4.1.
  `appendix/divergences.md` lists the known cases.

### 9

- §6 — the registered codes gain `persona_id_substituted`, for the
  report **HIVEMIND-BRIDGE-1 §4.3** requires when a peer asks for a
  persona identity the server has not loaded. §4.3 named this shape
  and no code. §6 points a client at `code` as the field to branch on,
  and forbids parsing `reason` for control flow, so a report with no
  registered code gave the peer nothing to branch on, and the one
  signal §4.3 exists to send could not be read. `data` names the
  requested identity and the resolved one, or states that the session
  resolved to no-persona mode.
- §6 — the paragraph after the table now names all three entries that
  report something other than a chain verdict. `backend_unavailable`
  reports a delivery failure, the `HELLO` half of
  `session_field_forbidden` reports a refusal the chain never saw, and
  `persona_id_substituted` reports a resolution on a message that was
  admitted and answered.
- §7 — the **MUST** bullet for the wire shape names the substitution
  report beside the chain denial and `backend_unavailable`.
- §6 — two words follow the new row. The table was introduced as "the
  following deny codes" and the `code` row read "the deny code", while
  the table already held `backend_unavailable` and now holds a
  resolution report. Both now say "code", so the registry and its
  entries agree.

### 8

- §6 — the registered deny codes gain `session_field_forbidden`: a
  client whose credential holds no grant for the field declared a
  node-owned session field (**HIVEMIND-BRIDGE-1 §4.2**), and `data`
  names the field. On a `HELLO`, which the chain does not see, a server
  reports the refusal in this shape and keeps the connection, as
  `backend_unavailable` already reports a non-chain event in it.

### 7

- §2.1 (new) — the **direction** of admission is stated. The chain runs
  over what a connected node sends this node, on the path into the
  answering backend, and a node **MUST NOT** run it over a message it
  sends to a connected node. The rule was implicit in the word
  "inbound" and in **HIVEMIND-NODE-1 §3.3**, and an implementation
  could read the chain as symmetric. The allowed-types whitelist of §4
  is not restated; §2.1 points at the §4 rule from draft 6.
- §1, §7 — the scope list and the conformance bullets carry the
  direction.

### 6

- §4 — the allowed-types whitelist is stated to name the message types
  a client **MAY SEND**. It governs admission of messages from that
  client only. A server **MUST NOT** filter a message it delivers to a
  client against that client's whitelist. Routing decides what a client
  receives.
- §7 — the **MUST NOT** list gains the matching bullet.

### 5

- §4 — the "a deployment **MUST** express binary permission as an
  explicit per-client grant" rule is **deleted**. No such grant exists:
  the whitelist holds message types, has no per-payload-tag entry, and
  the only binary decision the gate makes is deny-when-empty. The real
  rule and its exposure — one binary grant is all binary grants — are
  stated instead.
- §2 — the "the admin flag is informational only" sentence is scoped to
  the chain **runner**, which is the only place it was true. The three
  privileges the flag really carries are described: originating a
  `BROADCAST`, claiming the reserved session id, and the allow branch
  in the reserved-session gate.
- §4.1 (new) — the non-removable **reserved-session gate** is
  specified, with its `session_id_default_forbidden` code.
- §6 — the denial message type is named: **`hive.policy.denied`**. The
  section specified the fields but never the type a client listens for.
  `backend_unavailable` is registered as the delivery-failure code that
  reuses the same shape.

### 4

- §4 — the implementation-status notes are removed from the normative
  text and recorded in `appendix/divergences.md`. The gate
  requirements are unchanged.

### 3

- §4 — the binary hole is closed. The gate was defined purely in
  `msg_type` terms and a `BINARY` payload has no `msg_type`, so an
  implementation could be literally conformant while a client with an
  empty whitelist still sent binary payloads. Verified against the
  shipped gate. The gate now **MUST** deny every binary payload from a
  client whose whitelist is empty, and a deployment **MUST** express
  binary admission as an explicit per-client grant. Deny-by-default is
  unchanged.
- §5, §7 — resolved the fail-open self-contradiction. §5 permitted a
  per-entry `optional` mark while §7 forbade "a switch that makes
  admission fail open", and `optional` is exactly such a switch. §5
  now states that the mark is per entry and **MUST NOT** be honoured
  for the gate, from configuration or from the caller. §7 forbids only
  a switch that makes the gate fail open or that disables fail-closed
  chain-wide.
- §7 — the denial-shape MUST is narrowed from "every rejection" to
  every **chain** denial. Several rejection paths are silent by
  design: a failed authentication, a malformed envelope, an unsafe
  binary filename, and the connection-level origination checks, which
  disconnect.
- §6 — the denial table gains the `bin_type` field, which a binary
  denial emits alongside `denied_type: "binary"` and which was
  undocumented.
- §2, §1 — "always first" is corrected to first **within the chain**,
  with a forward reference to the connection-level checks of NODE-1
  §4, which run before the chain.
- §4 — the freshness MUST and the non-removable MUST are both kept and
  carry implementation-status notes. A credential-store error makes
  the gate fall back to the connection-time snapshot, so a revocation
  never lands; and a chain injected at construction bypasses the
  force-prepend of the gate.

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

### 11

- §4 — the preservation rule and the fidelity rule name the changes of
  §4.2 and §5 as their exceptions. The session in a reply is the
  session as the server changed it.
- §4.1, §7 — the branch for a server that does not translate sessions is
  removed, with its denial of the reserved id. Translation is the one
  rule.
- §4.2 — the server carries the session fields a peer declares and may
  change any of them, and any key of the message context. This is how it
  enforces permissions. It applies a change after the overlay of the
  message, and it is not required to report the change. It does not deny
  a message because its session declares a field, unless a policy that
  the operator installs denies it. The node-owned field list, the
  refusal with `session_field_forbidden` and the grant per field
  are removed.
- §4.2 — the ban on an orchestrator-side default in the place of a
  declared value binds the overlay, not a change that the server makes
  after it.
- §4.3 — the section is removed, with the resolution of a persona that
  is not loaded and its report. The server carries the `persona_id` that
  the peer declares, and Layer 1 decides its effect (§4.2).
- §5 — a mutation can change the message context as well as the session.
  The closed set of changes names §4.2.
- §3.2 — the reason for the admission of a message that sets
  `destination` is removed. The rule stays.
- §7 — the conformance lists follow §4, §4.1, §4.2 and §5, and the
  **MAY** list names the change of §4.2.
- Compatibility: the wire shape does not change. `pipeline` follows the
  baseline rule of §4 like each other field, so a server that drops a
  `pipeline` declared at `HELLO` when a message omits it does not satisfy
  §4. A server that replaces a `persona_id` because the persona is not
  loaded does not satisfy §4.2. `appendix/divergences.md` lists the known
  cases.

### 10

- §3.1 — the server **overwrites** the Layer-1 `source` and `peer` keys
  with the peer identity it minted, and carries no value the peer wrote in
  either. The clause required only that the injected message "carries a
  unique identifier", which a reader satisfies by accepting a unique id the
  peer supplied. The shipped server has never done that, and a peer that
  names its own `source` names another peer. The clause also named only
  `source`, while the server stamps both keys.
- §3.1 — the **shape** of a peer identity is explicitly undefined. No
  conformance point reads anything out of the identity.
- §3.2 — the section gains the inbound half it lacked: the server sets
  `destination` itself, to the name the acting agent implementation was
  loaded under, and honours no value the peer sent. Several shipped clients
  set the key and none reads it back.
- §3.2 — when the server can not name the agent it sets a generic label of
  its own choosing, and that label names no peer and no node. No spelling
  is fixed. A node identity there would travel back to every peer as the
  `source` of its replies, which §3.3 forbids, and a node identifier is
  what loop suppression reads, which MSG-1 §5.1 keeps disjoint from a
  Layer-1 routing key.
- §3.2 — the unnamed "**SHOULD** strip Layer-1 routing metadata that is
  meaningless to the mesh peer" is removed. It named no field, so nothing
  could be tested against it, and the two strippings that are real are
  specified: §3.3 for `source`, §4 for the session namespace.
- §3.3 — topology hiding becomes a **MUST** and the section loses
  "(optional)". The `MAY` described an option no shipped server has, and
  six conformance suites assert the unconditional behaviour.
- §4 — the isolation rule says "the same Layer-1 **session** identity",
  and states that it reads nothing out of the shape of a peer identity.
- §5 — the closing sentence no longer claims to be the single authorized
  change to the Layer-1 payload. It contradicted §3.1 and §4, which also
  change it. The three authorized changes are named as a closed set.
- §7 — the prohibition "let a peer change the name of its session after
  `HELLO`" is narrowed to a **rename** of the session the connection
  declared at `HELLO`. A further declared name on the same connection is a
  further Layer-1 session, which §4 already required and four shipped
  bridges depend on. As written, the two clauses contradicted each other.
- §7 — the **MAY** list is empty, because topology hiding moved to §3.3.

### 9

- §4.3 — the substitution report names its code. The section required
  the report in the **HIVEMIND-POLICY-1 §6** shape and named no
  `code`, which is the one field §6 tells a client to branch on. The
  code is `persona_id_substituted`, registered in the §6 table, and
  `data` **MUST** name the requested identity and the resolved one, or
  state that the session resolved to no-persona mode. No new field,
  topic, or close code. The wire does not change for a server that
  already sends the report.

### 8

- §4.3 (new) — **the requested persona and the loaded set**. §4.2
  makes `persona_id` node-owned, and this section governs the peer
  whose credential grant names it. The peer's `persona_id` is a
  **request**, read exactly as **OVOS-PIPELINE-1 §5.5** reads a
  requested `pipeline_id`: the server **MUST** run it when the
  identity is in the loaded set and **MUST NOT** run one that is not.
  An unloaded request **MUST NOT** abort the message. The server
  **MUST** resolve the session instead, to the deployment's configured
  `persona_id` or, absent one, to no-persona mode by leaving the field
  out (**OVOS-PERSONA-1 §4**). The server **MUST** report the
  substitution to the peer in the **HIVEMIND-POLICY-1 §6** wire shape
  with the connection kept open, and **MUST NOT** carry the unloaded
  identity onward. The report is a **MUST**, not a **SHOULD**: §4.2
  already refuses to "take the rest of the `HELLO` and drop the field
  in silence" for the same field, and **OVOS-PIPELINE-1 §5.5** forbids
  the silent pipeline fallback by name. No new field, topic, or close
  code. The wire does not change.
- §1, §7 — the scope list names §4.3; the conformance lists carry the
  request-and-decide rule and its two prohibitions.

### 7

- §4.2 (new) — **field authority**. §4 keeps a peer's session contents
  intact but never says which fields the peer may declare. The field
  universe is the closed registry of **OVOS-SESSION-1 §3**. A
  **node-owned** field names a component of the node's own Layer-1
  stack, and the set is named in full: `pipeline`,
  `fallback_handlers`, the six transformer chains, and the nine
  restriction lists. A registered field whose owner specification makes
  the orchestrator its writer is node-owned whatever that list says,
  which adds `active_handlers`, `converse_handlers`, `response_mode`
  and `persona_id`. Every other registered field is peer-owned, which
  is also the **default** for a field the section does not name,
  because §4 forbids the server to drop a field it does not understand.
  `session_id` is outside the default: §4 and §4.1 require the server
  to stamp it. `location` is peer-owned and registered at
  **OVOS-SESSION-1 §3.5**.
  Carrying is not declaring: a peer that returns a node-owned field the
  server wrote into that session is not declaring it, because
  **OVOS-SESSION-2** §2.2, §2.5 and §3.2 make the reply session the one
  the peer sends next. The rules reach a value the peer originates.
  A peer-declared node-owned field is a request up the authority chain
  (**HIVEMIND-NODE-1 §3.1**) and stops at the node above, **at
  connection time and on each admitted message**, the two points §4.1
  names. On a message the admission chain denies it with
  `session_field_forbidden`. A `HELLO` is neither a `BUS` message nor a
  `BINARY` payload, so the chain never sees it: the server keeps the
  field out of the connection's baseline and reports the refusal in the
  **HIVEMIND-POLICY-1 §6** shape while the connection stays open. A
  credential record **MAY** carry a **grant**, per field and per
  credential, that lets one peer set one node-owned field. The grant is
  not administrative standing and does not exempt the connection from
  the session translation of §4.1. The section states plainly that,
  without a grant, it refuses a per-peer pipeline that a deployment may
  run today, and that the refusal is deliberate and visible rather than
  silent. The same field travels down as an order, injected at §5 and
  honoured, with no per-peer permission table on that path. The wire
  does not change.
- §1, §7 — the scope list names §4.2; the conformance lists carry the
  peer-owned default, the two enforcement points, and the prohibition
  on adoption and on silent removal.

### 6

- §3.4 — new. The Layer-1 context key `target_site_id` is bound to the
  mesh field of the same name. A server **MUST** deliver an outbound
  message that carries the key by the routed form of **HIVEMIND-MSG-1
  §5**, and **MUST NOT** select the peers of a direct `BUS` frame by a
  site identifier. **HIVEMIND-MSG-1 §5.2** points at §3 for the
  relationship between mesh identity and Layer-1 routing keys, and §3
  named only `source` and `destination`, so a Layer-1 sender had no
  specified way to address a site. The wire does not change:
  `target_site_id` is already an envelope field. §3.4 also asks for a
  log line when an outbound message reaches no peer and names no site.
- §1, §7 — the scope list and the conformance lists name §3.4.

### 5

- §4 — resolved in favour of the implementation: the peer **chooses**
  its `session_id` and names it in `HELLO`. The server pins it for the
  life of the connection and stamps it on every inbound payload. The
  previous "the server assigns it and **MUST NOT** adopt a peer-chosen
  id" text described no implementation and contradicted CRYPTO-1 §3.1
  step 5.
- §4 — isolation is stated as the server's obligation rather than a
  consequence of server-side naming: no two live connections may
  resolve to one Layer-1 identity, and a colliding newcomer is
  distinguished (§3.1) rather than allowed to evict the incumbent.
- §4 — the "deny a mismatched `session_id`" rule is withdrawn with the
  ownership change. §4.1's reserved-id restriction is unchanged.

### 4

- §4, §4.1, §6 — the implementation-status notes are removed from the
  normative text and recorded in `appendix/divergences.md`. The
  session-fidelity and ordering requirements are unchanged.

### 3

- §4 — the bridge mode is corrected. The old text required the server
  place the peer's session "intact" in the Layer-1 context and forbade
  reshaping it, which is OVOS-BRIDGE-1 §3.4.1 relaying mode. No
  implementation has ever done that, and doing it would let a peer
  session-hop into another peer's state or the orchestrator's. §4 now
  splits the session: HiveMind is a **managing-mode** bridge for
  `session_id` (server-owned, assigned at `HELLO`, immutable for the
  connection) and a **relaying-mode** bridge for the session contents,
  which **MUST** be preserved when the `session_id` matches.
- §4 — a mismatched `session_id` **MUST** be denied through
  POLICY-1 §6 rather than silently rewritten. The silent rewrite is a
  real gap the old text hid, and it carries an implementation-status
  note.
- §6 — the ordering MUST now names its mechanism: the server **MUST**
  serialize outbound delivery per peer through a single ordered queue.
  The bare MUST had no mechanism, scope key, or observable test. A
  note records that the shipped path has no outbound queue and calls
  the transport write from a foreign thread.
- §4.1 — the reserved-default-session MUST is kept and carries an
  implementation-status note: the reserved id reaches the OVOS bus
  from an unauthenticated peer.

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
