# Phase 05: Completeness — nothing left behind

The hardest part of clearing a room is proving the corners you didn't look at are actually empty. This phase is that proof.

## Objective

- Confirm **every** inventory node is `covered` and (where it matters) `verified`.
- Drive the discovery loop until it goes **dry**.
- Run a critic that hunts the **negative space** (what was *not* examined).
- **Self-verify contradictions** — the single most important discipline in this skill.

## Execution Steps

### Step 1: Reconcile the coverage ledger

Cross-check the Phase 01 inventory against findings/coverage. For every node, status must be `verified`, `covered` (looked at, nothing material), or `accepted-out-of-scope` (with a written reason). Any node still `open` is an un-cleared corner → send a finder back (Phase 03) for that node.

### Step 2: Loop-until-dry

For unbounded discovery (bugs, gaps, edge cases), a single pass undercounts the tail. Re-run finders (often with fresh angles) until **K consecutive rounds surface nothing new** (K from Phase 02). Dedup new findings against everything already *seen* (not just everything confirmed — else rejected items keep reappearing and the loop never converges). `log` each round's new-count so the tail is visible.

### Step 3: Completeness critic

Spawn a critic whose only job is to name what's missing:
- A node in the inventory that **no finder examined** (re-derive the inventory independently and diff).
- A **claim** with no corresponding verification.
- A **modality/angle not run** (a search axis, a scenario, a failure mode, a trust boundary).
- A **cross-cutting risk** no single branch owns (interactions, ordering, N+1, regressions, "does enabling X break Y?").

Whatever the critic finds becomes the next round of work (back to Phase 03) until the critic returns clean.

### Step 4: Self-verify contradictions (non-negotiable)

When two skeptics disagree, when a finder contradicts another branch, or when **the evidence contradicts your own earlier conclusion**, you do not pick a side by vibes. You **re-prove it yourself** with concrete commands/quotes:

- Run the actual command, read the actual lines, build the actual repro.
- Believe the fresh evidence over any prior belief — including your own first read and a green check. (A passing gate can be a *narrowed* gate: verify its scope, not just its exit code.)
- Record the resolved truth and what made the contradiction (it's often the most important finding in the room).

> This step exists because the corners that look clear are exactly where false comfort hides. If something "passed" or "looks fine," that is a prompt to verify *why*, not to move on.

## Output

- **File**: `coverage-ledger.md` — every node with final status; loop round counts; critic results; each contradiction and how it was resolved with evidence.
- **Gate**: do not proceed until the ledger has zero `open` nodes and the critic returns no new gaps.

## Next Phase

Proceed to [Phase 06: Synthesize](06-synthesize.md).
