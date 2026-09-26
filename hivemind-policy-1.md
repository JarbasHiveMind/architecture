# Policy Admission Chain Specification

**Spec ID:** HIVEMIND-POLICY-1 · **Version:** 1 · **Status:** Draft

This document defines **admission control** in a HiveMind server: the
chain of policies every inbound message crosses before reaching the
answering backend (§2), the verdict and mutation model (§3), the
mandatory message-type and reserved-session gates (§4), the
fail-closed rule (§5), and the wire shape of a denial (§6).

It builds on **HIVEMIND-MSG-1** (the messages being admitted) and
**HIVEMIND-CRYPTO-1** (which authenticates the sender — admission then
decides what that authenticated sender may do). Where a policy mutates
a message bound for a Layer-1 backend, the boundary at which it does so
is governed by **HIVEMIND-BRIDGE-1**.

The key words **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**,
**MAY**, and **RECOMMENDED** are used as in RFC 2119.

---

## 1. Scope

This specification defines:

- the **admission chain** (§2) — an ordered sequence of policies;
- the **direction of admission** (§2.1) — the chain runs on inbound
  messages only;
- the **verdict and mutation model** (§3) — allow/deny and the typed
  changes a policy may apply;
- the **message-type gate** (§4) — the first-in-chain, non-removable
  per-client whitelist — and the **reserved-session gate** (§4.1);
- the **fail-closed rule** (§5);
- the **denial wire shape** (§6) — what a denied client receives.

This specification does **not** define:

- **authentication** — proving *who* a client is is
  **HIVEMIND-CRYPTO-1**; admission decides *what* an authenticated
  client may do;
- the **specific policies** a deployment installs — beyond the
  mandatory gates (§4), the chain is configurable, and individual
  policies (quota, rate-limit, backend-specific blacklists) define their
  own codes and mutations;
- the **Layer-1 session fields** a backend-specific mutation may set —
  those belong to the host voice-OS specifications and are referenced
  via **HIVEMIND-BRIDGE-1**.

---

## 2. The admission chain

A server admits messages through an ordered **chain** of policies. Every
inbound message crosses the message-type gate (§4); in addition, every
message that carries application content — every `BUS` message and
every `BINARY` payload — **MUST** cross the full chain before reaching
the answering backend.

- The chain calls each policy **in order**.
- Each policy returns a **verdict** (§3): an allow (optionally carrying
  mutations) or a deny.
- The **first deny short-circuits** the chain: no later policy runs and
  the message is rejected.
- Mutations from an earlier allow verdict **MUST** be applied to the
  message **before the next policy sees it**, so each policy reasons
  over the message as shaped by those before it.
- After a message is successfully admitted and emitted, the chain
  **MAY** notify every policy for accounting or audit; such
  notifications **MUST NOT** change the verdict and their failures
  **MUST** be ignored.

The gate is first **within the chain**. A node **MAY** also apply
connection-level checks before the chain runs at all, such as the
routing-type origination permissions of **HIVEMIND-NODE-1 §4**. Those
checks are not chain policies, they return no verdict, and they are
outside the scope of this specification.

An administrative flag marking a client as privileged is
**informational to the chain runner**: the runner reads it for no
decision of its own, skips no policy because of it, and short-circuits
nothing. A policy that wishes to exempt privileged clients **MUST**
check the flag itself.

The flag is **not** inert in the system around the chain. It carries
three concrete privileges, each enforced by the component that owns
it:

- Only a privileged client **MAY** originate a `BROADCAST`. That is a
  connection-level origination check (**HIVEMIND-NODE-1 §4**), applied
  before the chain runs.
- Only a privileged client **MAY** claim the reserved default session
  id (**HIVEMIND-BRIDGE-1 §4.1**), both at connection time and on each
  admitted message.
- The mandatory reserved-session gate (§4.1) allows a privileged
  client and denies every other client that names the reserved id.
  That policy branches on the flag, as this section requires of any
  policy that wants an exemption.

Privilege is therefore a property of the **client**, not a bypass of
the chain: a privileged client still crosses every policy, the
message-type gate included.

### 2.1 The chain is inbound only

Admission runs in one direction. A node **MUST** run the chain over
the messages a connected node sends it, on the path into its answering
backend. A node **MUST NOT** run the chain over a message it sends to
a connected node.

A client authenticates to a server and the server admits what that
client asks of it. A message the server sends downward is the server's
own output, and a server that filtered its own output would be asking
a policy whether it may answer its own client. The trust is implicit
in the direction: a node accepts what the node above it sends, because
it chose to connect to that node and authenticated with it
(**HIVEMIND-CRYPTO-1**). A node that does not trust the node above it
does not connect to it.

The allowed-types whitelist has the same direction. §4 states that
rule: the whitelist names what a client **MAY SEND** and never what it
receives.

This is the chain-level half of the rule **HIVEMIND-NODE-1 §3.3**
states for the mesh: a node gates the connection, not the traffic it
forwards, and it enforces origination permissions on what a downstream
node originates.

---

## 3. Verdicts and mutations

A **verdict** is the unit a policy returns.

- An **allow** verdict permits the message to continue. It **MAY**
  carry one or more **mutations**.
- A **deny** verdict rejects the message. It **MUST** carry a stable,
  machine-readable **code** (§6), a human-readable **reason**, and
  **MAY** carry structured **data**.

A **mutation** is a typed change applied to the message before
downstream policies and the backend see it. Mutations are how a policy
shapes — rather than merely permits or rejects — a message: for
example, attaching a restriction that the backend will honour.
Mutation types are **specific to the backend** they target and travel
with the policy that targets that backend, not with this spec. A
mutation that targets a Layer-1 backend **MUST** apply its change at
the boundary defined by **HIVEMIND-BRIDGE-1 §5**.

Deny **codes** are stable identifiers meant for programmatic handling
(§6). A policy author **MUST** use stable codes and **SHOULD** reuse a
registered code only when its meaning matches.

---

## 4. The mandatory gates

Two gates are always present in a chain and cannot be removed by
configuration: the **message-type gate** below, and the
**reserved-session gate** of §4.1.

Every chain **MUST** begin with a **message-type gate** that is always
present, first within the chain, and **cannot be removed or
reordered**. It enforces a per-client **allowed-types whitelist**:

- A message whose `msg_type` is **not** in the client's whitelist
  **MUST** be denied with a stable type-disallowed code.
- The whitelist is **deny-by-default**: an empty whitelist denies
  every message.
- The gate **MUST** resolve the whitelist freshly enough that a grant
  or revocation takes effect without requiring the client to
  reconnect.

A **`BINARY`** payload carries no `msg_type`, so a gate written only in
`msg_type` terms never examines one. That is a hole, not an exemption:

- The gate **MUST** deny every `BINARY` payload from a client whose
  whitelist is empty. Deny-by-default applies to binary payloads
  unchanged.
- The whitelist grants **message types**. It has no per-payload-tag
  entry, so a non-empty whitelist is the whole of the gate's binary
  decision: a client that may send at least one message type may send
  every payload tag. A deployment that needs a finer split **MUST**
  add a policy that examines the tag. The gate does not provide one.
  Until it does, the exposure is that one binary grant is all binary
  grants.

The allowed-types whitelist is HiveMind's **Layer-2 gate**. It is a
property of the *client's mesh credentials*, **not** a Layer-1 session
field, and **MUST NOT** be confused with the session restrictions a
backend-specific mutation may inject (**HIVEMIND-BRIDGE-1 §5**).

The whitelist names the message types a client **MAY SEND**. It governs
admission of messages **from** that client and nothing else. A server
**MUST NOT** filter a message it delivers **to** a client against that
client's whitelist. What a client receives is decided by routing
(**HIVEMIND-MSG-1 §5**), not by the client's whitelist. A client whose
whitelist omits a reply type, such as `speak`, still receives that
reply.

### 4.1 The reserved-session gate

A second component is likewise always present and cannot be removed: a
gate over the **reserved default session id** of
**HIVEMIND-BRIDGE-1 §4.1**.

- A message whose session names the reserved id **MUST** be denied
  when the client holds no administrative standing, with a stable
  reserved-session code (§6).
- A privileged client (§2) **MUST** be allowed through it.

The gate belongs in the chain, and not in a backend-specific policy,
because the reserved id is a property of the bridge. An operator who
runs a non-Layer-1 backend removes the backend's policies and would
otherwise lose the restriction with them.

---

## 5. Fail-closed

The chain is **fail-closed by design**:

- Any exception raised by a policy, or by the application of a
  mutation, **MUST** be converted into a deny. The denial **SHOULD**
  name the offending policy or mutation in its structured data.
- If the chain itself cannot be constructed, the server **MUST** install a
  fallback that denies **every** message rather than admitting traffic
  unchecked.

A chain entry **MAY** be marked **optional**, meaning an exception in
that one policy is downgraded to an allow-without-mutations and the
chain continues. The mark is **per entry**: it changes how the chain
treats an exception from that one policy, and it never changes the
verdict of another. A server **MUST NOT** honour the mark on the
message-type gate (§4), whether the mark comes from configuration or
from the caller that built the chain.

There is no operator switch that makes the gate fail open, and none
that turns fail-closed off for the chain as a whole. On an
unauthenticated substrate, lenient-on-error admission is a security
defect, not a feature.

---

## 6. Denial wire shape

When the chain denies a message, the client **MUST** receive a `BUS`
message reporting the denial. The Layer-1 message type of that payload
is **`hive.policy.denied`**. The string is normative: it is the type a
client listens for, and a server **MUST** emit exactly it. Its payload
carries:

| Field | Meaning |
|---|---|
| `denied_type` | The `msg_type` of the rejected message, or the literal `binary` for a denied `BINARY` payload. |
| `bin_type` | Present only on a binary denial: the payload tag (**HIVEMIND-WIRE-1 §5**) of the rejected payload. |
| `code` | The stable, machine-readable code for what happened (§6 registers them). |
| `reason` | A human-readable explanation, for logs and UIs only. |
| `data` | Free-form structured fields set by the denying policy. |

A client **SHOULD** branch on `code`; `reason` is informational and
**MUST NOT** be parsed for control flow.

The following codes are **registered** by the chain and its
mandatory components; deployment policies mint their own:

| Code | Source | Meaning |
|---|---|---|
| `acl_disallowed_type` | message-type gate | `msg_type` not in the client's allowed-types whitelist. |
| `session_id_default_forbidden` | reserved-session gate | A client with no administrative standing named the reserved default session id (§4.1). |
| `session_field_forbidden` | bridge field authority | A client whose credential holds no grant for the field declared a node-owned session field (**HIVEMIND-BRIDGE-1 §4.2**); `data` names the field. On a message the chain denies it. On a `HELLO`, which the chain does not see, the server reports the refusal in this shape and keeps the connection. |
| `persona_id_substituted` | bridge persona resolution | The peer requested a `persona_id` that is not in the loaded set, and the server resolved the session to its own value instead (**HIVEMIND-BRIDGE-1 §4.3**); `data` names the requested identity and the resolved one, or states that the session resolved to no-persona mode. The message is admitted, and the connection stays open. |
| `policy_error` | chain runner | A policy or mutation raised; `data` names the offender. |
| `policy_chain_unavailable` | fallback | The chain could not be constructed at startup. |
| `backend_unavailable` | delivery | The message was admitted, and the backend behind this node could not be reached (**HIVEMIND-AGENT-1 §3.1**). |

Three entries in the table report something other than a chain
verdict, and each reuses this message and this shape so a client needs
one listener, not two. `backend_unavailable` reports a **delivery**
failure on a message the chain admitted. The `HELLO` half of
`session_field_forbidden` reports a refusal the chain never saw.
`persona_id_substituted` reports a **resolution**, not a refusal: the
message is admitted and answered, and the code names the one thing the
peer asked for that the server did not do. A client that branches on
`code` reads these three as reports and the rest as denials.

---

## 7. Conformance

### A server **MUST**:

- pass every `BUS` message and `BINARY` payload a connected node sends
  it through the chain before the backend (§2, §2.1);
- apply earlier-policy mutations before later policies run (§2);
- begin every chain with the non-removable, deny-by-default
  message-type gate (§4), and include the non-removable
  reserved-session gate (§4.1);
- convert any policy or mutation exception into a deny, and deny all
  traffic if the chain cannot be built (§5);
- deny a `BINARY` payload from a client whose whitelist is empty (§4);
- return the denial wire shape (§6) as a `hive.policy.denied` payload,
  with a stable `code`, on every **chain** denial, on an admitted
  message the backend could not receive (`backend_unavailable`), and on
  a persona substitution (`persona_id_substituted`,
  **HIVEMIND-BRIDGE-1 §4.3**).
  Rejections earlier than the chain, such as a failed authentication,
  a malformed envelope, or a connection-level origination check
  (**HIVEMIND-NODE-1 §4**), are not chain denials and this shape does
  not apply to them.

### A server **MUST NOT**:

- grant privileged clients special treatment in the chain runner
  itself (§2);
- make the message-type gate optional or reorder it (§4, §5);
- expose a switch that makes the message-type gate fail open, or that
  turns fail-closed off for the chain as a whole (§5);
- treat the allowed-types whitelist as a Layer-1 session field (§4);
- run the chain over a message it sends to a connected node (§2.1);
- filter a message it delivers to a client against that client's
  allowed-types whitelist (§4).

---

## See also

- **HIVEMIND-MSG-1** — the message types the gate whitelists.
- **HIVEMIND-WIRE-1** — the binary payload tags a binary denial names
  in `bin_type`.
- **HIVEMIND-NODE-1** — the connection-level origination checks that
  run before the chain.
- **HIVEMIND-CRYPTO-1** — authentication, which precedes admission.
- **HIVEMIND-BRIDGE-1** — the boundary at which a backend-targeted
  mutation is applied, and the distinction between the Layer-2 gate and
  Layer-1 session fields.
