# §3 — Architectural Patterns

> ⚠️ **AI-generated draft — not yet fully reviewed.** Supplementary
> context, not normative. Verify before relying on it.

## The plugin model

`hivemind-core` is assembled, not hard-coded. Four plugin types,
discovered through `hivemind-plugin-manager`, determine what a server is:

| Plugin type | Entry-point group | Chooses |
|---|---|---|
| Network | `hivemind.network.protocol` | How HiveMessages are transported (WebSocket, HTTP, MQTT, …) |
| Agent | `hivemind.agent.protocol` | Who answers the payload (OVOS bus, persona/LLM, media player) |
| Database | `hivemind.database` | Where client credentials live (JSON, SQLite, Redis) |
| Binary | `hivemind.binary.protocol` | Server-side STT/TTS/image handling |

A fifth type, **Policy** (`hivemind.policy`), supplies the admission
plugins of POLICY-1. The specs are written so that swapping any plugin
leaves the observable contract intact: WIRE-1 fixes the bytes
regardless of Network plugin; NODE-1 fixes routing regardless of Agent;
POLICY-1 fixes admission regardless of which policies are installed.

This is why the normative bodies never name a transport or a backend.
The MQTT transport and the OVOS agent are *configurations*, not parts
of the contract.

## The policy chain

POLICY-1 formalizes an admission pattern worth stating plainly:
**ordered, short-circuiting, fail-closed, mutation-carrying**. The
chain is not a single yes/no check but a pipeline where each policy may
allow, deny, or *reshape* the message for the next. The first deny
wins; any error becomes a deny; the message-type gate is always first
and cannot be removed.

The mutation mechanism is what lets Layer 2 enforce policy *through*
Layer 1 rather than around it. Instead of HiveMind maintaining a parallel
notion of "what skills this user may run," it writes a `blacklisted_skills`
session field (BRIDGE-1 §5) and lets the orchestrator's own pipeline do
the enforcing. Layer 2 decides; Layer 1 acts; neither duplicates the
other.

## Nested topology

A server that also connects upstream (NODE-1 §3.3) is the single idea
that turns a star into a tree. Each tier re-admits the traffic it
forwards, so authority is checked at every tier, not just at the
edge. `route`-based loop prevention (MSG-1 §5) is what keeps a
multi-path tree from becoming a packet storm.

## Opaque payloads

Across the specs, the inner payload is opaque to everything that merely
carries it: a node in between does not read `INTERCOM` (CRYPTO-1 §4), routers don't
rewrite wrapped envelopes (MSG-1 §4), and the bridge changes the Layer-1
payload only by the closed set of BRIDGE-1 §5: the identity stamp, the
session translation, the changes of the session and the message context,
and the persona resolution. Opacity is what makes the layers and the
tiers composable.
