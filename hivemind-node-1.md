# Node Roles, Relay Topology and Routing Specification

**Spec ID:** HIVEMIND-NODE-1 · **Version:** 1 · **Status:** Draft

This document defines the **mesh**: the roles a node can play (§2), how
nodes compose into relay and nested topologies (§3), how each routing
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
- **topology** (§3) — direct, relay, and nested arrangements and the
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

Two further roles are **reserved** for describing topology and are not
themselves connectable endpoints: **Hive** (a collection of nodes) and
**Master Mind** (the top-level node, which receives connections but
makes none).

A node **MUST** present a role consistent with its behaviour: a
Terminal **MUST NOT** accept downstream connections, and a Master Mind
**MUST NOT** initiate an upstream connection.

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

### 3.3 Relay and nested topology

A server **MAY** itself connect upstream to another server. In that role it
is a **relay node**: it holds its own credential store for its
downstream nodes and forwards messages upstream when they are not
resolved locally. This composes into nested, multi-tier topologies —
a local server aggregates nearby satellites and delegates to a central
server.

A relay node **MUST** apply its own admission control to traffic from
its downstream nodes before forwarding upstream, and **MUST** preserve
the envelope (**HIVEMIND-MSG-1 §4**) of any message it relays.

### 3.4 Loop prevention

Because a mesh may contain multiple paths, every node that forwards a
routing message **MUST** record its passage in the message's `route`
(**HIVEMIND-MSG-1 §5**) and **MUST NOT** forward a message whose
`route` already names it. This bounds every traversal in §4 and
guarantees termination.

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
  directly connected downstream node**. It does not travel upstream
  and is not re-broadcast by recipients.
- **`PROPAGATE`** — the node forwards the inner message to **every
  connected node, both downstream and upstream**, subject to loop
  prevention (§3.4). Propagation fans out across the whole reachable
  mesh.
- **`ESCALATE`** — the node forwards the inner message **upstream
  only**, toward the Master Mind. Escalation is how a node that cannot
  satisfy a request defers it to a higher authority. `HELLO`
  announcements travel by the same upward path.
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

**Scale boundary.** `BROADCAST`, `PROPAGATE`, `CASCADE`, and `PING`
are **unbounded floods**: loop prevention (§3.4) bounds each message's
loop traversal but not the total fan-out work a flood generates. These
primitives are intended for **small or sparse meshes** — the typical
site of one server plus its satellites. A deployment running a large
or densely cross-connected mesh **SHOULD** impose a hop-count ceiling
on flooding types as a deployment control.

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
   (consistent with **HIVEMIND-BRIDGE-1 §5**).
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

- present a role consistent with its connection behaviour (§2);
- apply its own admission control before relaying downstream traffic
  upstream (§3.3);
- preserve the relayed envelope (§3.3) and append itself to `route`,
  dropping already-seen messages (§3.4);
- honour the exact traversal direction of each routing type and not
  widen it (§4);
- stream `QUERY` answer chunks in order and emit a stream-completion
  terminator when the answer ends (§5);
- escalate rather than fabricate an answer when its backend yields
  nothing (§5);
- as originator, treat a query as failed when no chunk, completion, or
  timeout arrives within a deployment-configured interval (§5).

### A node **MUST NOT**:

- accept downstream connections in a Terminal role, or initiate
  upstream connections in a Master-Mind role (§2);
- forward a routing message whose `route` already names it (§3.4);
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
