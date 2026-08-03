# Node Roles, Topology and Routing Specification

**Spec ID:** HIVEMIND-NODE-1 · **Version:** 1 · **Status:** Draft

This document defines the **mesh**: the roles a node can play (§2), how
nodes compose into nested topologies (§3), how each routing
message type traverses that topology (§4), and the streaming contract
for natural-language queries (§5).

It builds on **HIVEMIND-MSG-1**, which defines the message types whose
routing this document makes normative, and on the per-hop session
established by **HIVEMIND-CRYPTO-1**.

The key words **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**,
**MAY**, and **RECOMMENDED** are used as in RFC 2119.

---

## 1. Scope

This specification defines:

- **node roles** (§2) — the positions a node can occupy in a mesh;
- **topology** (§3) — direct and nested arrangements and the
  authority direction;
- **routing semantics** (§4) — how `BROADCAST`, `PROPAGATE`,
  `ESCALATE`, `CASCADE`, and `PING` traverse the mesh;
- the **query streaming contract** (§5) — how a `QUERY` produces a
  streamed answer and terminates.

This specification does **not** define:

- the **message envelope or type registry** — that is
  **HIVEMIND-MSG-1**;
- **how a node is found or paired** — that is **HIVEMIND-DISCOVERY-1**;
- **admission control** — whether a node may send a routing type is
  **HIVEMIND-POLICY-1**;
- the **agent that answers a query** — the contract for the backend
  that produces answer chunks is defined in **HIVEMIND-AGENT-1**; this
  specification defines only the streaming envelope around it.

---

## 2. Node roles

Every participant in a mesh is a **node**. A node occupies one or more
of the following roles:

| Role | Meaning |
|---|---|
| **Candidate** | A node attempting to connect; not yet admitted. |
| **Node** | The general term: anything connected to the mesh. |
| **Mind** | A node that listens for connections and provides the answering backend. |
| **Slave** | A node that a Mind can partially control. |
| **Terminal** | A user-facing endpoint that connects to a Mind and does **not** itself accept connections. |
| **Bridge** | A node that connects an external service into the mesh. |
| **Fakecroft** | A Mind that presents a legacy assistant protocol to its clients. |

Two further roles are **reserved** for describing topology and are not
themselves connectable endpoints: **Hive** (a collection of nodes) and
**Master Mind** (the top-level node, which receives connections but
makes none).

This table is **descriptive**. A role names the position a node
occupies, and it helps a reader talk about a topology. No wire field
carries a role, and no node reads the role of another node, so a role
is not a checkable property. A Terminal normally accepts no downstream
connection, and a Master Mind normally makes no upstream connection,
but the behaviour a node shows on the wire, not its declared role, is
what the rest of this specification governs.

The term **server** is used throughout the HiveMind specifications for any
node that accepts connections and routes for the nodes below it — that
is, a node acting in a Mind or Master-Mind role. The term **satellite**
is used for a leaf node — typically a Terminal — that connects to a server
and does not route for others.

---

## 3. Topology

### 3.1 Authority direction

A mesh has a direction of **authority**. **Upstream** is toward the
Master Mind; **downstream** is toward the Terminals. Routing types
(§4) are defined relative to this direction, not to any physical
network layout.

### 3.2 Direct topology

In the simplest mesh, satellites connect directly to a single server. The
server authenticates each satellite (**HIVEMIND-CRYPTO-1**), admits its
messages (**HIVEMIND-POLICY-1**), and routes between the satellite and
the answering backend.

### 3.3 Nested topology

A server **MAY** itself connect upstream to another server. A server
with an upstream holds its own credential store for its downstream
nodes and forwards messages upstream when they are not resolved
locally. This composes into nested, multi-tier topologies — a local
server aggregates nearby satellites and delegates to a central server.

**What a node gates.** A node gates the **connection**, not the
traffic it forwards. For each of its downstream nodes it holds the
credential the node authenticated with and the origination permissions
that credential carries (§4), and it **MUST** enforce those
permissions on every message that node originates. A node that
originates a routing type it holds no permission for is misbehaving,
and the node above it refuses the message.

A node **MUST NOT** be required to run the admission chain of
**HIVEMIND-POLICY-1** over traffic it only forwards. That chain gates
the boundary into an **answering backend**, and an `ESCALATE`,
`PROPAGATE`, or `CASCADE` that a node only forwards reaches no backend
on that node. The chain runs where the message is finally injected, on
the node that owns that backend. A node that ran the chain over
forwarded traffic would deny mesh traffic against a whitelist meant
for a bus the message is not entering.

The trust model that follows is explicit: a node **vouches for its own
subtree**, and the node above it gates that node's own connection with
that node's own credential. A subtree is therefore only as trusted as
the node that fronts it, and an operator who does not trust a subtree
does not admit the node that fronts it.

A node **MUST** preserve the envelope (**HIVEMIND-MSG-1 §4**) of any
message it forwards, including its routing metadata
(**HIVEMIND-MSG-1 §5**).

### 3.4 Loop prevention

Because a mesh may contain multiple paths, every node that forwards a
`PROPAGATE`, an `ESCALATE`, a `CASCADE`, or a `PING` **MUST** record
its passage in the message's `route` (**HIVEMIND-MSG-1 §5**) and
**MUST NOT** forward a message whose `route` already names it. This
bounds every traversal of those types in §4 and guarantees
termination.

`BROADCAST` is not in that list. §4 defines it as a one-hop,
non-recursive delivery to the directly connected downstream nodes, so
it visits no node twice and cannot loop.

Two properties of that rule decide whether a mesh works at all, and
both are normative in **HIVEMIND-MSG-1 §5**. The identifier a node
records **MUST** be unique to it and stable across connections — its
public key, never a per-connection peer name. And the rule suppresses
**relaying only**: a node that finds itself already named in a
message's `route` **MUST** still handle that message locally, and
withhold only the onward fan-out. A node that instead discards the
message drops traffic it was the intended recipient of.

---

## 4. Routing semantics

Each routing message type expresses a traversal intent. The outer type
governs *how the message travels*; the inner wrapped message
(**HIVEMIND-MSG-1 §4**) governs *what happens on arrival*.

- **`BROADCAST`** — the node delivers the inner message to **every
  directly connected downstream node**. It does not travel upstream. A
  satellite that receives it **MUST NOT** re-broadcast it. A node
  that has downstream nodes of its own **MUST** fan it out to those
  nodes exactly once, which is how a broadcast reaches the lower tiers
  of a nested topology (§3.3).
- **`PROPAGATE`** — the node forwards the inner message to **every
  connected node, both downstream and upstream**, subject to loop
  prevention (§3.4). Propagation fans out across the whole reachable
  mesh.
- **`ESCALATE`** — the node forwards the inner message **upstream
  only**, toward the Master Mind. Escalation is how a node that cannot
  satisfy a request defers it to a higher authority.
- **`CASCADE`** — the node distributes the inner message across the
  mesh like `PROPAGATE`, but **gathers responses** from the nodes that
  receive it. Individual responses are optional; the originator
  collects whatever returns.
- **`PING`** — travels **wrapped inside a `PROPAGATE`** and fans out
  across the mesh; each recipient replies with its own `PING` carrying
  the same `flood_id` (likewise `PROPAGATE`-wrapped), and nodes drop
  messages whose `flood_id` they have already seen
  (**HIVEMIND-MSG-1 §4**). It exists to **map reachability and keep
  connections alive**, not to deliver application work.

A node **MUST** honour the traversal direction of the outer type and
**MUST NOT** widen it — for example, it **MUST NOT** turn an
`ESCALATE` into a mesh-wide `PROPAGATE`.

Node presence is announced by `PING`, which floods the mesh and maps
reachability. `HELLO` does not travel: it is a single-hop session
exchange between two directly connected nodes
(**HIVEMIND-MSG-1 §3**), and a node **MUST NOT** relay one.

**Origination permissions.** A node **MAY** restrict which routing
types each directly connected downstream node is allowed to originate.
These are connection-level checks on the originator's credentials, and
a node applies them **before** the admission chain of
**HIVEMIND-POLICY-1**. A node **MAY** treat a violation as
misbehaviour and close the connection instead of returning a denial.

Three permissions cover the routing types, and each covers more than
one type:

| Permission | Types it gates |
|---|---|
| Administrative standing (**HIVEMIND-POLICY-1 §2**) | `BROADCAST` |
| Escalation | `ESCALATE` and `QUERY` |
| Propagation | `PROPAGATE` and `CASCADE` |

`QUERY` is gated with `ESCALATE`, and `CASCADE` with `PROPAGATE`,
because each pair shares one traversal: a `QUERY` is an `ESCALATE`
that expects an answer, and a `CASCADE` is a `PROPAGATE` that expects
answers. A permission that covered only the answerless half would let
a node reach the same peers by asking a question instead of sending a
statement. An implementation **MUST NOT** split a pair.

**Scale boundary.** `BROADCAST`, `PROPAGATE`, `CASCADE`, and `PING`
are **unbounded floods**: loop prevention (§3.4) bounds each message's
loop traversal but not the total fan-out work a flood generates. These
primitives are intended for **small or sparse meshes** — the typical
site of one server plus its satellites. A deployment running a large
or densely cross-connected mesh **SHOULD** bound a flood by the length
of the message's `route` (**HIVEMIND-MSG-1 §5**), refusing to forward
a message that already carries more than a configured number of hops.
The `route` is the only hop record on the wire. The envelope has no
hop-count field, so a ceiling expressed in any other term is not
implementable.

---

## 5. Query streaming

A **`QUERY`** poses a natural-language question to the mesh and expects
a **streamed** answer. Its traversal is escalation-like: it travels
upstream and **stops at the first node able to answer**.

The streaming contract is:

1. A node that receives a `QUERY` hands the question to its answering
   backend, which produces a **sequence of answer chunks**.
2. Each chunk is relayed back toward the originator **as it is
   produced**, in order, preserving the per-originator FIFO guarantee
   (consistent with **HIVEMIND-BRIDGE-1 §5**). A chunk goes to the
   originator only, never to the other downstream nodes of the
   forwarding node.

3. When the backend has no more chunks, the node **MUST** send a
   **stream-completion control message** to mark the end of the
   answer. A receiver **MUST** treat that control message as the
   terminator and **MUST NOT** expect further chunks for the query.
4. If the backend produces **no answer at all**, the node **MUST NOT**
   fabricate an empty answer; instead it **SHOULD** escalate the
   `QUERY` further upstream so another node may answer. The escalation
   is silent on the wire; only when a declining node has **no
   upstream** does the originator receive an explicit
   `hive.query.timeout` error response (**HIVEMIND-AGENT-1 §5**).
5. Because escalation is silent, a stalled or vanished intermediate
   node would otherwise leave the originator waiting forever. An
   originator that has received **neither a further chunk, a
   `hive.query.complete`, nor a `hive.query.timeout`** within a
   deployment-configured interval **MUST** treat the query as failed
   and **MAY** re-issue it.

`CASCADE` reuses the same per-node streaming shape but scatters the
query across the mesh and gathers each node's stream rather than
stopping at the first responder.

---

## 6. Conformance

### A node **MUST**:

- enforce the origination permissions of each directly connected
  downstream node before it acts on that node's message (§3.3, §4);
- preserve the forwarded envelope (§3.3) and, for a `PROPAGATE`,
  `ESCALATE`, `CASCADE`, or `PING`, append itself to `route` and
  withhold the onward fan-out of an already-seen message (§3.4);
- fan a `BROADCAST` out to its own directly connected downstream nodes
  exactly once when it has downstream nodes, and not re-broadcast it
  when it is a satellite (§4);
- honour the exact traversal direction of each routing type and not
  widen it (§4);
- stream `QUERY` answer chunks in order and emit a stream-completion
  terminator when the answer ends (§5);
- escalate rather than fabricate an answer when its backend yields
  nothing (§5);
- as originator, treat a query as failed when no chunk, completion, or
  timeout arrives within a deployment-configured interval (§5).

### A node **MUST NOT**:

- forward a `PROPAGATE`, `ESCALATE`, `CASCADE`, or `PING` whose
  `route` already names it (§3.4);
- require the admission chain of **HIVEMIND-POLICY-1** to run on
  traffic it only forwards (§3.3);
- gate `QUERY` apart from `ESCALATE`, or `CASCADE` apart from
  `PROPAGATE` (§4);
- relay a `HELLO`, which is a single-hop exchange (§4);
- broaden a routing type's traversal direction (§4).

---

## See also

- **HIVEMIND-MSG-1** — the message types and the `route` / routing
  metadata used here.
- **HIVEMIND-DISCOVERY-1** — how a node finds and pairs with a server
  before joining the topology.
- **HIVEMIND-POLICY-1** — admission control applied at each server before
  routing.
- **HIVEMIND-AGENT-1** — the answering backend that produces the
  `QUERY`/`CASCADE` chunk stream and the `hive.query.complete`
  terminator this spec's §5 requires.
- **HIVEMIND-BRIDGE-1** — the FIFO and session guarantees a server honours
  when a `BUS`/`QUERY` crosses into a Layer-1 backend.
