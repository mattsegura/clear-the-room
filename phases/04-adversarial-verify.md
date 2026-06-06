# Phase 04: Adversarial Verify

A finding is a hypothesis until an independent check fails to kill it. Try to kill each one.

## Objective

- Refute every high-stakes finding with **independent** skeptics (not the finder that raised it).
- Use **diverse lenses**, not redundant copies, so different failure modes get caught.
- Correct severities; demote or drop findings that don't survive.

## Execution Steps

### Step 1: Select what to verify

Verify all `critical`/`high` findings, and any finding whose truth would change a decision. Lower-severity findings can pass through with a single read (note them; don't over-spend). See thresholds in [../specs/adversarial-verification.md](../specs/adversarial-verification.md).

### Step 2: Spawn skeptics prompted to REFUTE

For each finding, spawn N independent verifiers (N = the Phase 02 vote count). Each is told: **"Try to refute this. Re-read the actual evidence. Default to refuted/uncertain if you cannot reproduce it. If confirmed, give a concrete repro and the correct severity."** Return the verdict schema ([../templates/finding-schema.md](../templates/finding-schema.md)).

When N > 1, give each skeptic a **different lens** rather than cloning the prompt:
- **correctness** — does the logic actually do what's claimed?
- **security** — can an attacker reach/abuse it; what's the exploit?
- **edge/negative** — does it hold at boundaries, on errors, under concurrency, with empty/hostile input?
- **reproduce** — construct the literal repro (build the URL, run the command, trace the value) and see it happen.

Diversity beats redundancy: three identical refuters catch less than three lenses.

### Step 3: Tally and adjust

- Kill a finding if a **majority** of skeptics refute it.
- Keep + (re)label severity from the surviving verdicts.
- Promote `positive-confirmation` for claimed protections that genuinely hold (these are findings too — they tell the user what's solid).
- A refuted finding still earns a one-line note in the report ("considered, ruled out, because…") so it isn't re-raised.

### Step 4: Empirically prove the load-bearing ones yourself

For the highest-stakes findings (and any you'll headline), don't rely solely on agents — run the concrete check yourself (build the literal, run the command, read the exact lines). This is the same discipline as Phase 05's contradiction protocol, applied pre-emptively to the claims that matter most.

## Output

- **File**: `findings-verified.json` — each finding annotated with verdict, confidence, corrected severity, repro.

## Next Phase

Proceed to [Phase 05: Completeness](05-completeness.md).
