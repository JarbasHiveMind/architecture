# Server Discovery and Pairing Specification

**Spec ID:** HIVEMIND-DISCOVERY-1 · **Version:** 1 · **Status:** Draft

This document defines how a satellite **finds** a server to connect to
before the handshake begins: the discovery methods (§2), what an
announcement carries (§3), and the pairing of discovery with
out-of-band trust (§4).

It precedes **HIVEMIND-CRYPTO-1**: discovery answers *where the server
is*; the handshake then answers *whether to trust it*. Discovery is
explicitly **not** an authentication mechanism.

The key words **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**,
**MAY**, and **RECOMMENDED** are used as in RFC 2119.

---

## 1. Scope

This specification defines:

- the **discovery methods** (§2) — how a satellite learns a server's
  address;
- the **announcement contents** (§3) — the minimum a server advertises;
- **discovery and trust** (§4) — the relationship between finding a server
  and trusting it.

This specification does **not** define:

- **authentication or key exchange** — those are **HIVEMIND-CRYPTO-1**;
  a discovered address is never, by itself, a reason to trust a server;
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
| **mDNS** | LAN | Multicast-DNS service advertisement. The default method. |
| **UPnP/SSDP** | LAN | SSDP advertisement of a UPnP device description. Optional, off by default. |
| **GGWave** | Proximity | Audio enrollment between a server and a satellite in physical earshot. |
| **Manual** | Any | The server address is configured directly on the satellite. |

### 2.1 mDNS (default)

A server **SHOULD** advertise itself over multicast DNS, and a
satellite listens for that advertisement. mDNS is the **default
discovery method**: the reference server enables it out of the box. It
works only inside one multicast domain.

A separate UDP-broadcast method, HiveBeacon, was specified in earlier
drafts. That project is archived, its remains went into
hivemind-presence, and no UDP-broadcast module survives. Do not
implement it.

### 2.2 UPnP/SSDP

A server **MAY** advertise itself over SSDP and serve a UPnP device
description. The method is **optional** and the reference server keeps
it off by default. It needs the `upnpclient` and `requests` packages,
so a deployment that wants it installs them.

### 2.3 GGWave (proximity pairing)

For devices in physical earshot, a server and a satellite **MAY** run
an audio enrollment over their speakers and microphones. The exchange
has three messages:

1. The server emits `HMPSWD:<password>`, the site password.
2. The satellite answers `HMKEY:<access_key>`, the access key it wants
   to use.
3. The server answers `HMHOST:<ip>`, its address.

Both the site password and the access key cross the room in the clear.
Anyone within earshot, or with a microphone in the room, gets both.
Physical presence is the whole trust boundary here, and it is never a
substitute for the handshake (§4).

### 2.4 Rendezvous is not a discovery method

Earlier drafts listed a **rendezvous node** as a WAN discovery method
that exchanges connection details for peers behind NAT. That
description is wrong and this section keeps it only to correct it.

The rendezvous node is a store-and-forward relay for `INTERCOM`
application messages between nodes that are never online at the same
time. The condition it answers is temporal, not topological: the
sender posts a message, goes offline, and the receiver collects it
later. The relay holds message content, not connection details, and a
satellite learns no server address from it. See **HIVEMIND-MSG-1** for
the `RENDEZVOUS` message type. That type has no handler in the
reference server today.

### 2.5 Manual

A satellite **MAY** be configured with a server's address directly,
bypassing automatic discovery entirely. Manual configuration is the
most explicit method and is **RECOMMENDED** for fixed deployments.

---

## 3. Announcement contents

A discovery announcement exists to let a satellite **start a
connection**. It **MUST** carry enough to reach the server — at minimum a
network address — and **MAY** carry a human-meaningful server identifier
to help a user choose among several.

An announcement **MUST NOT** be relied upon to carry secrets: it is
usually unauthenticated and, for mDNS and SSDP, broadcast in the clear.
A satellite **MUST NOT** treat any field of an announcement as proof of
the server's identity.

GGWave pairing (§2.3) is the deliberate exception. It carries the site
password and the generated access key over the audio channel, and it
treats physical earshot as the trust boundary. A deployment **SHOULD**
confine pairing to a physical space it controls, and **SHOULD** rotate
the pairing password after enrollment.

---

## 4. Discovery and trust

Discovery and trust are **separate concerns**. Finding a server at an
address says nothing about whether that server is the intended one — an
attacker on the same network advertises over mDNS or SSDP as easily as
the real server does.

Therefore:

- A satellite **MUST** authenticate every discovered server through the
  handshake (**HIVEMIND-CRYPTO-1**) before exchanging any application
  message.
- A satellite **SHOULD** verify the server's public key out of band when
  the deployment's threat model warrants it, regardless of how the server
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
- authenticate every discovered server via the handshake before any
  application message (§4).

### An implementation **MUST NOT**:

- treat an announcement field as proof of server identity (§3);
- substitute proximity or any discovery signal for the cryptographic
  handshake (§4).

---

## See also

- **HIVEMIND-CRYPTO-1** — the handshake that authenticates a discovered
  server.
- **HIVEMIND-NODE-1** — the topology a satellite joins once connected.
- **HIVEMIND-MSG-1** — the `RENDEZVOUS` message type, used by the
  store-and-forward relay and not by discovery (§2.4).
