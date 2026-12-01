# Changelog

## 1.0.2 — 2026-12-01

What changed in this release:

- Filled in `MASTER_SPEC.md` as the agent-etiquette spec.
- Registry verified: the agent-etiquette skill is listed in repoverse-master's `SKILL_REGISTRY.md` with its exact trigger, "Use when an agent starts work or hands off."
- The Gold-variant agent-etiquette skill file was not touched.

What breaks in 1.0.2:

- Nothing breaking.

What a dev should check before updating:

- Read this entry first, then update only if they want the new bits.

## 1.0.1 — 2026-11-28

What changed in this release:

- agent-etiquette synced from its canonical (keeps this repo's own signature color).
- repo-audit synced from its canonical.
- skill-use synced from its canonical.
- likeness-gate synced from its canonical.

What breaks in 1.0.1:

- Nothing breaking.

What a dev should check before updating:

- Read this entry first, then update only if they want the new bits.

## v1.0.0 — 2026-11-21
- Initial public release of **Agent Etiquette**.
- Added lightweight root router `AGENTS.md` (progressive disclosure, 3-agent concurrency cap).
- Added modular protocol `skills/agent-etiquette/SKILL.md` (Zero Conversational Filler, Verified Actions Only, Rule of 2, Concurrency & Context Cap).
- Added structured multi-agent handoff contract in `schemas/handoff-schema.md` and `schemas/handoff.json`.
- Added prompt-based compliance suite in `tests/stress-tests.md`.
