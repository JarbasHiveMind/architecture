# Appendix — Design Notes and Context

**Non-normative.** This document is a companion to the HiveMind formal
specifications. It records design rationale, comparisons with other
systems, the catalogue of *deliberate* divergences from current
HiveMind code, and implementer-facing reference material that does not
belong in a normative specification body. Nothing here is binding — the
normative documents are HIVEMIND-MSG-1, HIVEMIND-WIRE-1,
HIVEMIND-CRYPTO-1, HIVEMIND-TRANSPORT-1, HIVEMIND-AUDIO-1,
HIVEMIND-NODE-1, HIVEMIND-DISCOVERY-1, HIVEMIND-CAP-1,
HIVEMIND-POLICY-1, HIVEMIND-AGENT-1, and HIVEMIND-BRIDGE-1.

Pointers to specific HiveMind code (file paths, class names, function
names) and to specific real projects are deliberately kept *out* of the
spec bodies and collected here, because implementation code moves and
specifications must not.

> ⚠️ **AI-generated draft — not yet fully reviewed.** The appendix
> content was produced by a large language model and has not yet been
> fully reviewed for accuracy, completeness, or consistency with the
> specifications. The normative specifications themselves are
> human-reviewed; this appendix is supplementary context. Readers
> should verify claims before relying on them.

The appendix content is split into topic-specific files:

| File | Section | Topic |
|------|---------|-------|
| [appendix/overview.md](appendix/overview.md) | §1 | About the HiveMind specs — the mesh, the two-layer model, the stack taxonomy |
| [appendix/comparisons.md](appendix/comparisons.md) | §2 | Comparison with other systems — message buses, brokers, federated chat |
| [appendix/patterns.md](appendix/patterns.md) | §3 | Architectural patterns — plugin model, policy chain, relay topology |
| [appendix/rationale.md](appendix/rationale.md) | §4 | Design rationale, per specification |
| [appendix/divergences.md](appendix/divergences.md) | §5 | Where the specs differ from current HiveMind code |
| [appendix/reference.md](appendix/reference.md) | §6 | Implementer reference — message-type, encoding, and deny-code tables |
| [appendix/gaps.md](appendix/gaps.md) | §7 | Known gaps and planned work — deferred specs, tooling |
