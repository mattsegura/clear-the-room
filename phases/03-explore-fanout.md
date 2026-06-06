# Phase 03: Explore (fan-out)

Send a finder into every branch at once. Each finder explores its leaves to the end and returns **structured, evidence-backed** findings — not prose.

## Objective

- Cover every branch concurrently (scaled by the Phase 02 plan).
- Make finders return findings in a fixed schema so verification and synthesis are mechanical.
- Mark inventory nodes `covered` as finders report.

## Execution Steps

### Step 1: Scout inline first (if the work-list isn't fully known)

If branches contain a list you must discover (files, endpoints, sources), enumerate it inline *before* fanning out (e.g. `git show --stat`, `grep -rl`, glob). Discover the work-list, then pipeline over it. You don't need the full shape before the task — only before the orchestration step.

### Step 2: Fan out finders (engine-dependent)

**Workflow engine** — use [../templates/workflow-script.md](../templates/workflow-script.md). One reviewer per branch (`pipeline(BRANCHES, review→verify)`), each forced to the finding schema. Default to `pipeline` (no barrier); use `parallel` only when a stage genuinely needs all prior results (e.g. dedup across the whole set).

**Parallel-Agent engine** — one `Agent` per branch in a single message, each given: its exact disjoint scope, the finding schema ([../templates/finding-schema.md](../templates/finding-schema.md)), and the instruction to **read the real source/evidence, not just summaries**, and to include **positive-confirmation** findings when a claimed protection genuinely holds.

### Step 3: Finder mandate (put this in every finder prompt)

- Explore your branch's leaves **to the end**. Do not stop at the first finding.
- Back every finding with a concrete quote / command output / file:line. No evidence → not a finding.
- Test **negative space**: edge cases, failure modes, the un-happy path, what the author would not want looked at.
- Do **not** trust claims, comments, or the happy path — verify against actual behavior.
- Return the finding schema (including `positive-confirmation` and `observation` kinds), nothing else.

### Step 4: Collect + mark coverage

Gather raw findings. Update the inventory: each visited leaf → `covered`. Note any branch a finder couldn't fully cover (→ feeds the loop in Phase 05).

## Output

- **File**: `findings-raw.json` (array of per-branch findings) + updated inventory.
- Each finding conforms to [../templates/finding-schema.md](../templates/finding-schema.md).

## Next Phase

Proceed to [Phase 04: Adversarial Verify](04-adversarial-verify.md).
