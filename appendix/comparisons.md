# §2 — Comparison with Other Systems

> ⚠️ **AI-generated draft — not yet fully reviewed.** Supplementary
> context, not normative. Verify before relying on it.

HiveMind occupies an unusual point in the design space: a message mesh
whose routing primitives are voice-assistant-shaped and whose security
model assumes an untrusted substrate. A few comparisons sharpen the
picture.

## Message buses (Mycroft messagebus, MQTT, ZeroMQ)

A local message bus assumes every participant is already trusted and on
the same machine or LAN. HiveMind is what you get when you take that
bus and stretch it across an untrusted network: every link is
authenticated and encrypted (CRYPTO-1), every message is admitted by a
fail-closed chain (POLICY-1), and routing gains direction and topology
(NODE-1) rather than a flat publish/subscribe. The Layer-1 bus message
still exists — it rides **inside** a `BUS` HiveMessage as an opaque
payload.

MQTT is interesting as a *transport* for HiveMind rather than a peer
model: a broker carries the frames while HiveMind keeps its own
end-to-end handshake and admission on top, because broker-level auth
alone does not satisfy the threat model.

## Brokered vs. meshed

A classic broker (one central server, many dumb clients) is the
degenerate single-server case of HiveMind. What HiveMind adds is **nesting**:
a server can be a client of another server, so authority composes into tiers.
`ESCALATE`/`PROPAGATE`/`CASCADE` are the primitives that make a tiered
mesh behave coherently — escalate defers upward, cascade scatters and
gathers, broadcast fans downward.

## Federated chat (Matrix, XMPP)

Federated chat federates *rooms and identities* across homeservers.
HiveMind federates *capability and control*: the unit is not a chat
room but an admitted message bound for a backend that may act on a
device. The `INTERCOM` end-to-end layer resembles federated chat's
end-to-end encryption — opaque to the nodes in between — but is used for control
traffic between specific peers, not human conversation. The HiveMind
bridges to Matrix, Mattermost, DeltaChat, and others are exactly that:
**bridge nodes** (NODE-1 §2) that translate an external chat system
into mesh messages.

## What HiveMind is not

It is not a voice assistant (that is Layer 1), not an LLM wrapper (a
persona agent is one possible backend among several), and not a
cloud service (the default deployment is peer-to-peer over a LAN with
no infrastructure beyond a beacon broadcast).
