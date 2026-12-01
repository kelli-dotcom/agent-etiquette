# Agent Etiquette — Master Spec

This is the master spec for agent-etiquette, the multi-agent workflow
rules repo. It says what this repo must be and what the etiquette skill
must do. The seed template it started from lives in repoverse-master;
this file is the agent-etiquette version of it, filled in from the
repo's own docs.

## What this repo is

- One repo, one project, one job: the rules agents work by — handoffs,
  loop caps, and manners. A repo that does two jobs gets split.
- A kit, public and MIT, and anyone can use it. See `LICENSE`.
- This repo is the home of the agent-etiquette skill itself. The copy
  here is the canonical Gold variant. Every other repo pins this copy
  and keeps its own signature color.

## What the kit is

- Multi-agent workflow rules, structured JSON handoff schemas, and
  Rule-of-2 loop caps for AI coding agents.
- Who it is for: anyone running more than one AI agent on the same work
  — a person, or an agent handing work to another agent.
- The skill: `skills/agent-etiquette/SKILL.md` (4,240 bytes, Gold
  variant, canonical). Install it into any repo with
  `bash scripts/install-agent-etiquette.sh --target <your-repo>`.
- The contract: `schemas/handoff.json` and `schemas/handoff-schema.md`.
  Validate a handoff with `node scripts/validate-handoff.mjs
  <handoff.json>`.
- The live preview: `preview/index.html` — a handoff validator and
  Rule-of-2 simulator on GitHub Pages.

## What it does, and what it does NOT do

- Sets the rules: max 3 concurrent agents, max 2 retries then halt,
  verified artifacts only, one 5-line handoff between agents.
- It does not run agents. It does not pick which agent does a job.
  It does not fire skills — that is auto-fire, in repoverse-master.
- It does not write the work. It governs how the work is handed over.

## The standard files

This repo carries the standard files from the master: the README, the
agent contract, the license, the ignore list, the env example, the
changelog, the handoff, the mistakes log, the llms map, the contributing
guide, the package file, the manifest, the why, the feather standard, the
security note, the code of conduct, the verify script, the new-repo script,
the start-here spec, the example, the agent-etiquette skill, the repo-audit
skill, the skill-use skill, the likeness-gate skill, the nation model, the
routes map, the smoke test, the pull request template, the issue template,
and the CI workflow. The check is `node tests/smoke.test.mjs`. It must pass.

## The master rules

- Propose first, build only after explicit approval. An information
  request is never build approval. Show the exact wording first, wait for
  the yes, then build.
- One bit at a time. Build one piece, test it, report it, then move on.
- Define first. No layout, no app, no feature is built without a brief
  first: the feature list, the style guide, one job per screen, and the
  states per screen. The brief is approved in exact words before any
  builder is sent.
- Never silently change a brand colour. A fix that would change a colour,
  a token, or a brand value is reported first, and a human decides.
- No private data in public repos. No keys, no passwords, no databases,
  no uploads, no .env files. Ever.
- Product code stays private unless the owner says public.
- Verify before reporting. Never claim a task is complete from the build
  alone. Check it with a direct tool result, a file read, an exit code, or
  a test pass. If it cannot be verified, say so plainly.
- Rule of 2. A failing command, build, or edit gets at most 2 retries
  with the same error. Then halt, report the exact error, and wait.
- Every repo carries ROUTES.md, the map of how the repos work together.
- Every repo records skill use in HANDOFF.md under "Skills used", one
  line per skill per use.
- NATION.md is the motherboard. Every new repo gets a layer and a
  position in it before it is built.

## The budgets (Feather Standard)

- A code file stays under 20 KB.
- A skill stays under 8 KB, plain, zero dependencies. The etiquette
  skill here is 4,240 bytes.
- A theme file stays under 8 KB.
- A kit engine stays under 6 KB.
- A single theme's CSS stays under 400 bytes.
- Contrast: text at 4.5:1 for AA and 7:1 for AAA, muted text at 4.5:1 for
  AA. Measure text against the surface it sits on, and take the worst case.
- Measured Dec 1, 2026: this repo is 124,125 bytes in total. The smoke
  test checks the per-file budgets, not the total.

## A per-project spec

The project spec is `docs/START_HERE.md`. It is still a blank template
— filling it in is still open. `docs/SETUP_GUIDE.md` holds the setup:
install, validate, and the live preview. The project spec is approved in
exact words before anything is built from it. A spec that is only a draft
is marked draft, and nothing is built from a draft.

## Skills

- A skill is one job, written plain, under 8 KB, with zero dependencies.
- Shared skills live in the master, in `skills/`. A new repo from the
  master gets them all. The shared skills are agent-etiquette, repo-audit,
  skill-use, and likeness-gate. This repo carries all four, and its
  agent-etiquette copy is the canonical one the others pin.
- A skill never names the owner. It says "the owner approves", never a
  person's name. A buyer becomes the owner of their own copy.
- Registry: the agent-etiquette skill is listed in repoverse-master's
  `SKILL_REGISTRY.md`, trigger "Use when an agent starts work or hands
  off." — the same words as the skill file.

## Before a launch or a sale

- The repo is audited with the repo-audit skill. The audit measures every
  claim a second time from the raw files. No claim ships without a
  measurement behind it.
- The copy is checked with the owner's likeness gate before it ships.
- The offer is checked with the positioning and empathy skills before it
  is sold.
- Nothing brand-affecting ships unseen. The owner approves the exact
  wording first.
