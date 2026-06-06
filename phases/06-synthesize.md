# Phase 06: Synthesize

Roll the tree back up into one prioritized, evidence-backed report a human can act on — and that honestly states what is *not* certain.

## Objective

- Produce a report that leads with the verdict, ranks by severity, and proves every claim.
- Make coverage and residual unknowns explicit (the honesty layer).

## Execution Steps

### Step 1: Order and group

Sort findings by corrected severity (critical → info). Group by branch/theme. Merge duplicate facets of the same root issue into one entry (don't double-count). Keep refuted findings in a short "considered & ruled out" list.

### Step 2: Write the report

Follow the report schema in [../specs/coverage-and-quality.md](../specs/coverage-and-quality.md):

- **Bottom line** — the one-paragraph verdict and the single most important thing.
- **Confirmed issues** — by severity, each with `severity · location (file:line/node) · evidence (quote/command) · why it matters · repro/exploit · recommendation`.
- **Positive confirmations** — claimed protections that genuinely hold (so the reader knows what's solid and doesn't re-litigate it).
- **Coverage map** — what was examined (inventory → status), loop rounds, and what the critic checked. This is the "nothing left behind" receipt.
- **Residual unknowns / out-of-scope** — what was *not* fully verified and why (env-heavy checks not run, things needing human/runtime verification, accepted out-of-scope nodes). Never imply total coverage you didn't achieve; **state caps and drops explicitly**.
- **Triage order** — suggested sequence to address findings.

### Step 3: Reconcile against your own earlier reads

Before finalizing, check the report against any conclusion you stated earlier in the session. If the audit changed a prior call (it often does — that's the point), say so plainly and correct it. Faithful reporting > looking consistent.

### Step 4: Faithful framing

If checks failed, show the output. If a step was skipped, say so. State done-and-verified things plainly without hedging; flag uncertain things as uncertain. Match severity to reality — don't inflate or soften.

## Output

- **The report** — delivered to the user (and saved to the scratch dir for large runs).

## Next Phase

If the user wants action, proceed to [Phase 07: Handoff](07-handoff.md). Otherwise the room is clear — stop here.
