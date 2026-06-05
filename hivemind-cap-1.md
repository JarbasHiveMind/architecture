# Capability Advertisement Specification

**Spec ID:** HIVEMIND-CAP-1 · **Version:** 1 · **Status:** Draft

This document defines how a node tells the hub **what it can do** — its
hardware and where it splits processing — so the hub can route media
appropriately. It defines when the advertisement is sent (§2), its
open-vocabulary shape (§3), the meaning of absence (§4), and how a hub
may act on it (§5).

It extends the encrypted identity exchange of **HIVEMIND-CRYPTO-1 §3**
(in which a node already sends its session and site identifier) and is
consumed chiefly by **HIVEMIND-AUDIO-1** (which media a node can send or
receive).

> **Forward-looking.** Of the HiveMind specifications, this is the most
> prescriptive relative to current implementations: nodes today
> advertise a site identifier but not a structured capability set. This
> document specifies the mechanism that fills that gap; see
> `appendix/divergences.md`.

The key words **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**,
**MAY**, and **RECOMMENDED** are used as in RFC 2119.

---

## 1. Scope

This specification defines:

- **when** a capability advertisement is sent (§2);
- its **shape** (§3) — an open vocabulary of capability facts;
- the **meaning of an absent or partial advertisement** (§4);
- how a hub **uses** capabilities (§5).

This specification does **not** define:

- **discovery** — finding a hub is **HIVEMIND-DISCOVERY-1**; capability
  advertisement happens *after* a node has connected and authenticated;
- **authentication** — the encrypted channel this rides on is
  established by **HIVEMIND-CRYPTO-1**;
- a **closed capability schema** — the vocabulary is open and grows by
  registration, not by a fixed enum.

---

## 2. When it is sent

A node advertises its capabilities in the **encrypted identity message
it sends after the handshake completes** (**HIVEMIND-CRYPTO-1 §3.1**,
step 5) — the same message that already carries its session and site
identifier. Capability advertisement **MUST** travel encrypted: it
describes a node's hardware and is not for eavesdroppers.

A node **MAY** re-advertise if its capabilities change within a session
(for example, a peripheral is attached). A hub **MUST** treat a later
advertisement as replacing the earlier one for that node.

---

## 3. Shape

A capability advertisement is a set of **capability facts** — named,
structured assertions about what the node can do. The vocabulary is
**open**: a node includes the facts it knows, omits the rest, and a hub
ignores facts it does not understand.

The following **well-known facts** are defined; all are optional:

| Fact | Meaning |
|---|---|
| `audio.input` | The node can capture audio (has a microphone). May carry the supported PCM `sample_rate`/`sample_width`/`channels` (**HIVEMIND-AUDIO-1 §2**). |
| `audio.output` | The node can play audio (has a speaker). Presence implies it can receive `TTS_AUDIO`. |
| `display` | The node has a screen. May carry a resolution. |
| `processing.wakeword` | The node detects the wake word locally. |
| `processing.stt` | The node performs speech-to-text locally. |
| `processing.tts` | The node performs text-to-speech locally. |

The processing facts together describe the node's **split**
(**HIVEMIND-AUDIO-1 §6**): which stages it runs locally and, by
omission, which it offloads to the hub.

A node **MUST NOT** assert a fact it cannot honour — advertising
`audio.output` commits the node to accepting `TTS_AUDIO`. Asserting a
capability is a promise, not a hint.

New facts are registered by adding them to this specification in a new
version; a node **MAY** also include vendor-specific facts under a
clearly namespaced key, which a hub **MUST** ignore unless it
understands them.

---

## 4. Absence

Capability advertisement is **optional**, and absence is meaningful:

- A node that sends **no** advertisement, or omits a given fact, asserts
  **nothing** about that capability. The hub **MUST** treat an absent
  fact as **unknown**, not as **false**.
- For unknown capabilities a hub **MUST** fall back to **deployment
  defaults** — the conservative assumptions a hub makes about an
  un-advertised node (typically: a basic voice satellite with mic and
  speaker, processing offloaded). A hub **MUST NOT** refuse to serve a
  node merely because it advertised nothing.

This keeps capability advertisement backward-compatible: existing nodes
that send only a site identifier continue to work under the hub's
defaults.

---

## 5. How a hub uses capabilities

A hub **MAY** use advertised capabilities to shape what it sends a node;
all such use is an optimization over the defaults of §4, never a
security control:

- It **SHOULD NOT** send `TTS_AUDIO` to a node that has not advertised
  `audio.output` (**HIVEMIND-AUDIO-1 §4**) — though under §4 defaults a
  hub may assume output for an un-advertised node.
- It **MAY** use the processing facts to anticipate which audio tag a
  node will send (a `processing.wakeword` node sends per-utterance STT
  payloads; a node without it streams `RAW_AUDIO`).
- It **MUST NOT** treat a capability fact as an admission or
  authorization signal. What a node *may do* is **HIVEMIND-POLICY-1**;
  what it *can do* is this spec. A node does not gain permission by
  advertising a capability, nor lose it by omitting one.

The separation matters: capabilities describe hardware, the policy chain
describes rights, and conflating them would let a client widen its
privileges by lying about its hardware.

---

## 6. Conformance

### A node **MUST**:

- send any capability advertisement encrypted, after the handshake
  (§2);
- assert only facts it can honour (§3);
- treat re-advertisement as a full replacement (§2).

### A hub **MUST**:

- treat an absent fact as unknown and fall back to deployment defaults,
  not refuse service (§4);
- ignore capability facts it does not understand (§3);
- never use a capability fact as an admission or authorization signal
  (§5).

### A node **MUST NOT**:

- advertise a capability it cannot honour (§3);
- send a capability advertisement in the clear (§2).

---

## See also

- **HIVEMIND-CRYPTO-1** — the encrypted identity message this rides on.
- **HIVEMIND-AUDIO-1** — the media decisions capabilities inform.
- **HIVEMIND-DISCOVERY-1** — finding the hub, which precedes this.
- **HIVEMIND-POLICY-1** — rights, which capabilities must never be
  confused with.
