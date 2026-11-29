# Master Manifest — where every file came from

Every file here came from one of Kelli's own repos, or was written short
and plain for this template where no good source existed. Nothing came
from the web or from a repo that is not hers. Copy this master, put your
idea in the middle, and the rest is already there.

## Why this is the Repoverse

- `WHY_REPOVERSE.md` — Written for this template. In plain words: what
  a repoverse is, what a fractal repo means, and the three checks that
  make the name true. Every new repo starts from this master. Nothing
  here is dead weight.
- `SECURITY.md` — Written for this template. Short and plain. Reports go
  to crtatechsolutions@gmail.com, no private details in public.
- `CODE_OF_CONDUCT.md` — Written for this template. One short page: be
  kind and plain. Only archetype-agent-vault had one before.
- `scripts/new-repo.mjs` — Written for this template. One command copies
  the master to a new folder and fills in the project name. It does not
  create a GitHub repo or push.
- `FEATHER_STANDARD.md` — Written for this template, from feather-themes
  (engine under 6 KB, one theme about 300 bytes) and feather-speed
  (light by design). One rule everywhere: code under 20 KB, theme under
  8 KB, master template under 160 KB total, kit engine under 6 KB, first
  screen under 50 KB of the project's own code. Docs and pictures are
  not counted. `scripts/verify.mjs` checks the per-file budget with node
  only, and reports any code file over budget by name and size. The
  first-screen budget is measured in the browser, not by the check. The
  budget numbers are hers to fix.

## Root files

- `README.md` — Written for this template. Plain words, one page, one
  sentence per file, so a non-tech-savvy owner can use it. Cut from the
  long feather-themes and openflex READMEs.
- `AGENTS.md` — Written for this template, from the hard rules in
  feather-themes (7 tokens only, WCAG gate, sync invariant) and openflex
  (4-stage loop, proof before push-off), plus her standing rules:
  propose first, build only after approval, no silent brand colour
  changes, no private data in public, product code private unless she
  says so, verify before reporting.
- `LICENSE` — Copied as-is from feather-themes (MIT, Copyright (c) 2026
  CRTA Tech Solutions). Openflex uses the same text. MIT is for public
  kits only; private product code must use proprietary instead.
- `.gitignore` — From openflex plus the getcrowd lines (app.db, blobs/,
  uploads/, sessions/, dist/). The 37-byte minimal .gitignore in
  agent-etiquette, github-trending-kit, and archetype-agent-vault was
  NOT used — it only covers .DS_Store, .env, .vscode, and *.log, and
  would let a database slip through.
- `.env.example` — From openflex (DATABASE_URL and AI_API_KEY
  placeholders), rewritten generic so it fits any project. Placeholder
  values only. No real keys.
- `CHANGELOG.md` — Style from agent-etiquette and archetype-agent-vault
  (short, one entry per version), plus the opt-in rule from
  feather-themes CHANGELOG.md: read it first, update only if you choose,
  stay on the old version as long as you want.
- `HANDOFF.md` — Style from feather-themes HANDOFF.md, the most detailed
  in the repoverse, cut to one template with one example entry.
- `mistakes.md` — Style from openflex mistakes.md (what happened, root
  cause, fix, never repeat), one example entry plus standing rules. The
  example is openflex mistake 1, shortened: a script running its main
  code on import. The full openflex log (10,418 bytes) was NOT copied.
- `llms.txt` — Style from feather-themes llms.txt (agent entry points,
  key paths, verification command), rewritten for this template.
- `CONTRIBUTING.md` — Written for this template. Short plain rules,
  from the shared pull request checklist used by 8 of her repos.
- `package.json` — Style from feather-themes package.json (name, version,
  type module, one verify script), cut to the minimum. Name and
  description are placeholders to fill in.

## Folders

- `docs/START_HERE.md` — Style from getcrowd's numbered docs
  (00_MASTER_BUILD_DIRECTIVE.md to 07_WORK_SEQUENCE_AND_REPORTING.md),
  cut to ONE page: idea, who for, what it does, what it does not do,
  how to check it, what is left to do.
- `examples/example.md` — Written for this template. Only
  universal-master-context has a true examples/ folder, and its example
  (hardware-profiles.md) is a big hardware table, too heavy to copy.
  This template has ONE tiny example instead, showing the shape of a
  project built from it.
- `scripts/verify.mjs` — Written for this template. One zero-dependency
  check that every required file is present. Modelled on verify-all in
  feather-themes and validate-handoff in agent-etiquette.
- `skills/agent-etiquette/SKILL.md` — Copied as-is from agent-etiquette.
  Already in 8 of her repos, it is the shared behaviour rule for AI
  agents (zero filler, verified actions only, Rule of 2, 3-agent cap).
- `skills/repo-audit/SKILL.md` — Written for this template, from the audit
  of feather-themes. It proves a repo does what it says, measuring
  every claim a second time from the raw files, and records what counts
  as a finding.
- `skills/skill-use/SKILL.md` — Written for this template. It makes sure
  the skills were used. The record is in HANDOFF.md under "Skills used".
- `skills/likeness-gate/SKILL.md` — Written for this template. The free
  gate: it checks copy against a short voice standard the owner writes
  by hand, before it ships. Human HQ is the paid method that builds it.
- `MASTER_SPEC.md` — Written for this template, from the owner's standing
  rules. The master spec for every repo and project: what a repo must
  be, what a per-project spec must hold, what a skill must do, and what is
  checked before a launch or sale.
- `NATION.md` — Written for this template. The motherboard: every repo has
  a layer and a position, like a country. Read it before creating one.
- `ROUTES.md` — The data map and highway. Five highways, the table of
  every repo, and the guide to the right ways. Every repo has it.
- `tests/smoke.test.mjs` — From agent-etiquette's install-and-schema
  test, cut to ONE smoke test. The full suite (9,518 bytes) was NOT copied.
- `.github/pull_request_template.md` — From the shared pull request
  template in 8 of her repos (openflex: summary, why, verification
  checklist), rewritten generic.
- `.github/ISSUE_TEMPLATE/bug-report.md` — From archetype-agent-vault's
  bug-report.md, stripped of archetype fields, kept tiny and generic.
- `.github/workflows/ci.yml` — From openflex ci.yml, trimmed to install
  plus one check gate (checkout, setup Node, run the smoke test). The
  Bun setup, handoff-contract gate, typecheck, and build steps are
  openflex only. The maintenance.yml workflow was also left out.

## What is NOT in this template, and why

- `src/` — Created by the project, not the template. The README says to
  create it.
- `demo/` and `preview/` — Project content, not template structure.
  Left out for weight.
- `schemas/` — Agent-etiquette's handoff schemas belong to that repo's
  multi-agent work, not to every new repo.
- `CODE_OF_CONDUCT.md` — Corrected: this file IS in the template now,
  187 bytes, one short page. Only archetype-agent-vault had one before.
- `FUNDING.yml`, `Dockerfile`, `docker-compose.yml` — Openflex only.
  They belong to that app, not to a master template.
- `CONTEXT.md` — Openflex only. Left out; HANDOFF.md covers the same job here.
- `agent-etiquette.lock.json` — Present in 8 repos; it pins a skill
  version per repo. Left out; add it per repo if that repo uses the skill.
- The 44 skills in archetype-agent-vault — Left out. Only the shared
  agent-etiquette skill is in this template. Add other skills per project.
- `maintenance.yml` workflow — Openflex only. Left out.
- `.env`, `app.db`, `blobs/`, `node_modules/`, `dist/` — Never in any
  template. They are private or generated, and .gitignore keeps them out.
