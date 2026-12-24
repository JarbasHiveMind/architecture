# §4 — Design Rationale, Per Specification

> ⚠️ **AI-generated draft — not yet fully reviewed.** Supplementary
> context, not normative. Verify before relying on it.

## HIVEMIND-MSG-1 — why a closed type registry

The routing intent of a message is carried by its outer `msg_type`, and
the registry is closed, because routing must be decidable without
inspecting the payload. A node that would have to parse and
understand application content to know whether to forward upstream or
downstream could neither stay fast nor stay opaque. `THIRDPRTY` exists
so that an *application* extension never requires touching the *routing*
registry: the traffic of an application gets one type, and a node
forwards or ignores a payload it does not understand rather than
rejecting it. Its senders are the applications of other people, so the
type does not depend on a part of HiveMind that sends it.

## HIVEMIND-WIRE-1 — why encodings and a binary frame coexist

JSON-with-encoding is the lowest common denominator that survives any
transport and any language; the binary frame exists because raw audio
streamed as base64-in-JSON is wasteful. The 5-bit message-type field is
deliberately wider than the current type count — it reserves room to
grow the registry without a header redesign. Compression is per-block
and optional because it pays off only on large payloads and is pure
overhead on small control messages.

## HIVEMIND-CRYPTO-1 — why ephemeral keys and a second layer

The substrate is assumed hostile: an unauthenticated bus on an open
network. Per-connection ephemeral session keys mean a captured key
expires when the connection does, and a fresh PBKDF2 salt per handshake
means two devices sharing a password still don't share a key. The
`INTERCOM` second layer exists because per-hop encryption protects a
message *from the network* but not *from the nodes in between*; control traffic
between two specific peers sometimes needs to be opaque to the servers in
between, and only end-to-end encryption gives that.

## HIVEMIND-NODE-1 — why authority has a direction

Broadcast, propagate, escalate, and cascade are distinguished by
direction relative to authority, not by physical layout, because the
mesh's meaning is hierarchical: a leaf that cannot answer *escalates*
to something more capable; a server that wants every child to act
*broadcasts* down. Collapsing these into one "send to neighbours"
primitive would lose the semantics that make a tiered smart home
coherent. Query stops at the first answerer because a spoken question
wants *an* answer, fast — not every node's answer.

## HIVEMIND-DISCOVERY-1 — why discovery is not trust

Every automatic discovery method is spoofable: anyone on the LAN can
answer a beacon or advertise over mDNS. Making discovery a separate,
explicitly-untrusted concern from authentication prevents the classic
mistake of trusting a device because it was "found on our network." The
handshake is the only thing that confers trust; discovery only confers
an address.

## HIVEMIND-POLICY-1 — why fail-closed with no override

On an unauthenticated bus, an admission system that fails *open* on
error is worse than none, because it advertises safety it doesn't
deliver. The spec forbids a fail-open switch deliberately: an operator
who could flip it would eventually flip it under pressure and forget.
The escape hatch that does exist — marking a single chain entry
`optional` — is scoped to one non-load-bearing policy and can never
apply to the message-type gate.

## HIVEMIND-BRIDGE-1 — why a conformance spec, not a new contract

HiveMind could have defined its own session and routing model. It
doesn't, because the value is in *reusing* the voice OS's, so that a
skill written for a standalone OVOS device works unchanged behind a
server. BRIDGE-1 is therefore phrased as conformance to OVOS-BRIDGE-1 and
OVOS-SESSION-1/2: HiveMind earns the right to sit in front of Layer 1
by honouring Layer 1's contracts exactly, adding only the one thing
Layer 1 left out — Layer-2 admission, injected as a session mutation at
the one authorized boundary.
