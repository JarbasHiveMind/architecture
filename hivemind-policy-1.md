# Policy Admission Chain Specification

**Spec ID:** HIVEMIND-POLICY-1 · **Version:** 1 · **Status:** Draft

This document defines **admission control** in a HiveMind server: the
chain of policies every inbound message crosses before reaching the
answering backend (§2), the verdict and mutation model (§3), the
mandatory message-type gate (§4), the fail-closed rule (§5), and the
wire shape of a denial (§6).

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
- the **verdict and mutation model** (§3) — allow/deny and the typed
  changes a policy may apply;
- the **message-type gate** (§4) — the always-first, non-removable
  per-client whitelist;
- the **fail-closed rule** (§5);
- the **denial wire shape** (§6) — what a denied client receives.

This specification does **not** define:

- **authentication** — proving *who* a client is is
  **HIVEMIND-CRYPTO-1**; admission decides *what* an authenticated
  client may do;
- the **specific policies** a deployment installs — beyond the
  mandatory gate (§4), the chain is configurable, and individual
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

An administrative flag marking a client as privileged is
**informational only**: the chain grants it no special treatment. A
policy that wishes to exempt privileged clients **MUST** check that
flag itself.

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

## 4. The message-type gate

Every chain **MUST** begin with a **message-type gate** that is always
present, always first, and **cannot be removed or reordered**. It
enforces a per-client **allowed-types whitelist**:

- A message whose `msg_type` is **not** in the client's whitelist
  **MUST** be denied with a stable type-disallowed code.
- The whitelist is **deny-by-default**: an empty whitelist denies
  every message.
- The gate **MUST** resolve the whitelist freshly enough that a grant
  or revocation takes effect without requiring the client to
  reconnect.

The allowed-types whitelist is HiveMind's **Layer-2 gate**. It is a
property of the *client's mesh credentials*, **not** a Layer-1 session
field, and **MUST NOT** be confused with the session restrictions a
backend-specific mutation may inject (**HIVEMIND-BRIDGE-1 §5**).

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
chain continues. The message-type gate (§4) **MUST NOT** be optional.
There is no operator switch that makes the chain fail open: on an
unauthenticated substrate, lenient-on-error admission is a security
defect, not a feature.

---

## 6. Denial wire shape

When the chain denies a message, the client **MUST** receive a `BUS`
message reporting the denial. Its payload carries:

| Field | Meaning |
|---|---|
| `denied_type` | The `msg_type` of the rejected message. |
| `code` | The stable, machine-readable deny code. |
| `reason` | A human-readable explanation, for logs and UIs only. |
| `data` | Free-form structured fields set by the denying policy. |

A client **SHOULD** branch on `code`; `reason` is informational and
**MUST NOT** be parsed for control flow.

The following deny codes are **registered** by the chain and its
mandatory components; deployment policies mint their own:

| Code | Source | Meaning |
|---|---|---|
| `acl_disallowed_type` | message-type gate | `msg_type` not in the client's allowed-types whitelist. |
| `policy_error` | chain runner | A policy or mutation raised; `data` names the offender. |
| `policy_chain_unavailable` | fallback | The chain could not be constructed at startup. |

---

## 7. Conformance

### A server **MUST**:

- pass every `BUS` message and `BINARY` payload through the chain
  before the backend (§2);
- apply earlier-policy mutations before later policies run (§2);
- begin every chain with the non-removable, deny-by-default
  message-type gate (§4);
- convert any policy or mutation exception into a deny, and deny all
  traffic if the chain cannot be built (§5);
- return the denial wire shape (§6) with a stable `code` on every
  rejection.

### A server **MUST NOT**:

- grant privileged clients special treatment in the chain runner
  itself (§2);
- make the message-type gate optional or reorder it (§4, §5);
- expose a switch that makes admission fail open (§5);
- treat the allowed-types whitelist as a Layer-1 session field (§4).

---

## See also

- **HIVEMIND-MSG-1** — the message types the gate whitelists.
- **HIVEMIND-CRYPTO-1** — authentication, which precedes admission.
- **HIVEMIND-BRIDGE-1** — the boundary at which a backend-targeted
  mutation is applied, and the distinction between the Layer-2 gate and
  Layer-1 session fields.
