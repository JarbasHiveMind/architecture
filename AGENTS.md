# AGENTS.md — architecture (HiveMind Formal Specifications)

One-line summary: the source-of-truth, implementation-agnostic
specifications for the HiveMind distributed voice-assistant mesh — the
HiveMessage envelope and message types, wire encoding and binary
framing, the handshake and session encryption, node roles and mesh
routing, hub discovery, the policy admission chain, and the voice-OS
bridge conformance. This repository contains **prose specifications in
Markdown only — no code, no package, no build.**

## Setup

Nothing to install. The deliverables are Markdown files at the
repository root plus topic files under `appendix/`. To read them, open
the files. To validate links/structure, use any Markdown tooling you
prefer; none is mandated by the repo.

## Test

There are no automated tests in this repo (it ships no code). The
natural home for executable conformance tests against these specs is the
`hivescope` in-process topology simulator (see `appendix/gaps.md` §7).

## Lint / Typecheck

None configured. No linter, no type checker, no CI.

## Layout

Each normative spec is a single Markdown file at the repo root, grouped
into three stacks:

- **Wire stack** — `hivemind-msg-1.md` (HiveMessage envelope +
  message-type registry) → `hivemind-wire-1.md` (encodings + binary
  framing) → `hivemind-crypto-1.md` (handshake, identity, session
  encryption) → `hivemind-transport-1.md` (WebSocket/HTTP/MQTT/Usenet
  bindings) → `hivemind-audio-1.md` (audio binary transport).
- **Mesh stack** — `hivemind-node-1.md` (node roles, relay topology,
  routing, query streaming) → `hivemind-discovery-1.md` (hub discovery
  and pairing) → `hivemind-cap-1.md` (capability advertisement).
- **Admission and integration stack** — `hivemind-policy-1.md`
  (admission chain, verdicts, mutations, deny codes) →
  `hivemind-agent-1.md` (answering-backend contract) →
  `hivemind-bridge-1.md` (Layer-2 conformance to OVOS-BRIDGE-1 /
  OVOS-SESSION-1 / OVOS-SESSION-2).

Non-normative companions: `README.md` (canonical spec index + reading
order), `GLOSSARY.md`, `CHANGELOG.md` (per-spec version history),
`APPENDIX.md` (index) and `appendix/*.md` (overview, comparisons,
patterns, rationale, divergences, reference, gaps).

No entry-point group: this repo is not a plugin/skill/provider — it
declares no packaging.

## Conventions

Organization hard rules (state and obey, briefly):

- Branches: work on `dev`, stable is `master`. **Never `main`.**
- This repo ships no `version.py`. The general rule still holds: never
  hand-edit version files. Here, **spec versions are different** — each
  spec carries its own `Version` field, bumped manually in the PR that
  changes its normative content (see README "Contributing").
- New repos are private by default; never make a source repo public
  without asking.
- Commit identity: `JarbasAi <jarbasai@mailfence.com>`.
- Reference `OpenVoiceOS/gh-automations` reusable workflows at `@dev`
  (when CI is eventually added).
- No meta-commentary: describe current state only — no history, no
  dates, no "before times". Specs are prescriptive, not descriptive.

Repo-specific contribution rules (from README):

- Specifications are versioned documents, not living wikis. **Every
  change to normative content MUST be a pull request, never a direct
  commit.**
- A PR altering normative content MUST bump that spec's `Version` field
  in its header AND add a matching `CHANGELOG.md` entry.
- PRs touching only non-normative material (`APPENDIX.md`, `appendix/`,
  `GLOSSARY.md`, `README.md`, examples) do not need a version bump.

## Gotchas

- The appendix files carry an "AI-generated draft — not yet fully
  reviewed" banner; the normative root specs are human-reviewed. Do not
  treat appendix claims as authoritative.
- All specs are at **Draft** status. Current HiveMind implementations
  may diverge; per the README's "Authority", a divergence is an
  implementation bug, not a spec defect. Known divergences are
  catalogued in `appendix/divergences.md`.
- Keep code/file/class pointers and project names (`hivemind-core`,
  `poorman_handshake`, `message.py`, …) OUT of the normative spec
  bodies — they belong in `appendix/` so the specs stay
  implementation-agnostic. The one allowed exception is the normative
  cross-reference to sibling HiveMind specs and to the OVOS specs in
  `hivemind-bridge-1.md`, which conforms to them by ID and version.
