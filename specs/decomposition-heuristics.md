# Decomposition Heuristics

How to turn any target into a coverage tree whose leaves are atomic and verifiable. Used in Phase 01.

## When to use

| Phase | Usage |
|-------|-------|
| 01 Scope & Decompose | Pick the enumerator for the target type; build branches and leaves |
| 05 Completeness | Re-derive the inventory independently to diff against what was covered |

## Principle

A good leaf is **atomic** (one thing), **verifiable** (a concrete check can confirm/deny it), and **assignable** (one finder can own it). If a node is none of those, split it. Always add an explicit **adversarial branch** for the negative space.

## Enumerators by target type

### Commit / PR / diff
- Branches = themes/dimensions touched (per subsystem or per claim cluster).
- Inventory = `git show --stat <sha>` (every changed file), every claim in the message / "Verified" list, every new public symbol, every new/changed config & migration.
- Leaves = a file's change, a single claim, a single new guard/invariant.
- Adversarial branch: weakened gates (tests/lint/contracts relaxed to pass?), regressions, silent scope reductions, generated/large files hiding edits.

### Codebase / subsystem
- Branches = modules, layers, data flows, trust boundaries.
- Inventory = entry points, routes/endpoints, exported APIs, DB tables/migrations, external integrations, jobs/crons, config/secrets.
- Leaves = one route, one function/invariant, one boundary crossing.
- Adversarial branch: auth/tenant isolation, input trust, error/leak paths, concurrency/races, the un-happy path.

### Deployed system / release
- Branches = surfaces (web/api/webhooks/jobs), auth, data, infra/config.
- Inventory = every public surface, every secret/credential, every webhook + its verification, every migration's apply-safety, every third-party call.
- Leaves = one surface's behavior, one secret's enforcement, one webhook's signature+replay handling.
- Adversarial branch: SSRF/IDOR/injection, replay, missing-secret behavior, preview/staging exposure, fail-open vs fail-closed.

### Research question
- Branches = sub-questions / competing hypotheses.
- Inventory = every claim, every source, every assumption, every counter-position.
- Leaves = one claim ↔ its evidence; one source's credibility.
- Adversarial branch: disconfirming evidence, base rates, source bias, "what would make this false?".

### Design / plan / architecture
- Branches = components, data model, states, non-functional requirements.
- Inventory = every requirement, every component, every state transition, every failure mode, every NFR (perf/security/cost/ops).
- Leaves = one requirement ↔ how the design satisfies it; one failure mode ↔ its handling.
- Adversarial branch: missing requirements, unhandled states, scaling/ordering/partial-failure, reversibility.

## Recursion stop rule

Stop splitting a branch when each leaf can be confirmed or denied by a single, concrete check (a read, a command, a repro, a source). If you can't name the check that would settle a leaf, it isn't a leaf yet.
