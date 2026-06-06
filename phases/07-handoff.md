# Phase 07: Handoff (optional implement + verify)

Clear-the-room is audit/explore. This phase is the bridge to *fixing* what it found — only when the user opts in.

## Objective

- Turn confirmed findings into changes safely, in parallel where possible, behind a real test gate — without regressing anything and without blind-editing what can't be verified.

## Execution Steps

### Step 1: Offer, don't assume

After the report, ask whether to implement the fixes. Do not start editing on the strength of an audit alone. If the user opts out, stop — the report stands.

### Step 2: Plan disjoint, dependency-ordered work

- Build any **shared foundation** (helpers, types, schemas) **first**, yourself, so parallel workers only read it.
- Partition fixes by **disjoint file sets** so parallel implementers never collide. Map every file to exactly one owner.
- Sequence by dependency: foundation → independent groups (parallel) → integration.

### Step 3: Fan out implementers, gate centrally

- Spawn implementation agents (e.g. `code-developer`) on disjoint scopes. Tell each: edit only its files, keep changes type-correct, add **rejection-path / negative tests** for new guards, and **not** run the full suite/build (the orchestrator owns the central gate to avoid concurrent thrash).
- After integration, run the **central gate yourself**: typecheck, lint, the full test suite, and any contract/security checks. Keep the prior green baseline green. Fix fallout before proceeding.

### Step 4: Refuse to blind-edit the unverifiable

Some fixes touch surfaces you cannot verify here (precompiled bundles, product-flow/UX, money paths, migrations that need a live DB, anything outward-facing or hard to reverse). For these: prefer editing the **source + the project's own build/regenerate step** over hand-editing generated output; make the **smallest safe change**; and **explicitly flag** what still needs human/runtime verification rather than claiming it's done. When a correct fix needs a tested DB RPC or a runtime click-through you can't do, say so and leave it as a precise recommendation.

### Step 5: Report and commit only when asked

Summarize each fix mapped to its finding, with the gate results (real numbers). Commit/push only on explicit request; if committing, stage explicitly (never sweep generated caches), branch first if on the default branch, and use the repo's commit conventions.

## Output

- Implemented changes (working tree), a fix→finding map, central-gate results, and an honest list of what still needs manual/runtime verification.
