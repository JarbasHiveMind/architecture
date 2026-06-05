# Hub Discovery and Pairing Specification

**Spec ID:** HIVEMIND-DISCOVERY-1 · **Version:** 1 · **Status:** Draft

This document defines how a satellite **finds** a hub to connect to
before the handshake begins: the discovery methods (§2), what an
announcement carries (§3), and the pairing of discovery with
out-of-band trust (§4).

It precedes **HIVEMIND-CRYPTO-1**: discovery answers *where the hub
is*; the handshake then answers *whether to trust it*. Discovery is
explicitly **not** an authentication mechanism.

The key words **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**,
**MAY**, and **RECOMMENDED** are used as in RFC 2119.

---

## 1. Scope

This specification defines:

- the **discovery methods** (§2) — how a satellite learns a hub's
  address;
- the **announcement contents** (§3) — the minimum a hub advertises;
- **discovery and trust** (§4) — the relationship between finding a hub
  and trusting it.

This specification does **not** define:

- **authentication or key exchange** — those are **HIVEMIND-CRYPTO-1**;
  a discovered address is never, by itself, a reason to trust a hub;
- the **transport** the connection then uses — that is the transport
  plugin's concern;
- **service advertisement formats of third-party systems** — where a
  method reuses an existing discovery system, that system's own format
  governs the on-wire bytes.

---

## 2. Discovery methods

A satellite **MUST** support at least one discovery method and **MAY**
support several. The defined methods are:

| Method | Reach | Summary |
|---|---|---|
| **Beacon** | LAN | A zero-dependency UDP broadcast on the local network. The default method. |
| **mDNS** | LAN | Multicast-DNS service advertisement; optional, via a presence component. |
| **GGWave** | Proximity | Audio-encoded pairing for devices in physical earshot. |
| **Rendezvous** | WAN | A dead-drop exchange through a rendezvous node when peers cannot reach each other directly. |
| **Manual** | Any | The hub address is configured directly on the satellite. |

### 2.1 Beacon (default)

A hub **SHOULD** periodically emit a UDP broadcast on the local network
announcing its presence; a satellite listens for it. Because it
requires no extra dependency or infrastructure, beacon is the **default
discovery method**. It works only within a broadcast domain.

### 2.2 mDNS

A hub **MAY** advertise itself over multicast DNS via a presence
component. mDNS is **optional** and is appropriate where the network
already relies on multicast service discovery.

### 2.3 GGWave (proximity pairing)

For devices in physical proximity, a hub **MAY** advertise connection
parameters as an **audio** signal that a nearby satellite decodes
through its microphone. Proximity pairing binds discovery to physical
presence, which is itself a weak trust signal but never a substitute
for the handshake (§4).

### 2.4 Rendezvous

When two peers cannot connect directly — for example across NAT — they
**MAY** exchange connection details through a **rendezvous node** that
acts as a dead-drop. The rendezvous node relays bootstrap information
only; it **MUST NOT** be assumed to be trusted with message content,
which remains protected by **HIVEMIND-CRYPTO-1** end to end where
`INTERCOM` is used.

### 2.5 Manual

A satellite **MAY** be configured with a hub's address directly,
bypassing automatic discovery entirely. Manual configuration is the
most explicit method and is **RECOMMENDED** for fixed deployments.

---

## 3. Announcement contents

A discovery announcement exists to let a satellite **initiate a
connection**. It **MUST** carry enough to reach the hub — at minimum a
network address — and **MAY** carry a human-meaningful hub identifier
to help a user choose among several.

An announcement **MUST NOT** be relied upon to carry secrets: it is
typically unauthenticated and, for beacon and mDNS, broadcast in the
clear. A satellite **MUST NOT** treat any field of an announcement as
proof of the hub's identity.

---

## 4. Discovery and trust

Discovery and trust are **separate concerns**. Finding a hub at an
address says nothing about whether that hub is the intended one — an
attacker on the same network can answer a beacon or advertise over
mDNS.

Therefore:

- A satellite **MUST** authenticate every discovered hub through the
  handshake (**HIVEMIND-CRYPTO-1**) before exchanging any application
  message.
- A satellite **SHOULD** verify the hub's public key out of band when
  the deployment's threat model warrants it, regardless of how the hub
  was discovered.
- Physical-proximity discovery (GGWave) **MAY** be used as a
  convenience to bootstrap pairing, but **MUST NOT** replace the
  cryptographic handshake.

Discovery makes connection *possible*; the handshake makes it *safe*.

---

## 5. Conformance

### An implementation **MUST**:

- support at least one discovery method (§2);
- include at least a reachable address in any announcement it emits
  (§3);
- authenticate every discovered hub via the handshake before any
  application message (§4).

### An implementation **MUST NOT**:

- treat an announcement field as proof of hub identity (§3);
- substitute proximity or any discovery signal for the cryptographic
  handshake (§4).

---

## See also

- **HIVEMIND-CRYPTO-1** — the handshake that authenticates a discovered
  hub.
- **HIVEMIND-NODE-1** — the topology a satellite joins once connected.
- **HIVEMIND-MSG-1** — the `RENDEZVOUS` message type reserved for
  rendezvous exchange.
- **HIVEMIND-CAP-1** — what a node advertises about itself once
  connected and authenticated.
