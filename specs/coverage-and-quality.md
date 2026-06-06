# Coverage & Quality

The "nothing left behind" accounting, the severity model, and the report schema. Used in Phases 05–06.

## When to use

| Phase | Usage |
|-------|-------|
| 05 Completeness | Maintain the ledger; run loop-until-dry; gate on full coverage |
| 06 Synthesize | Severity model + report schema |

## Coverage ledger

Every inventory node from Phase 01 carries one status:

| Status | Meaning |
|--------|---------|
| `open` | not yet examined — an un-cleared corner (must not remain at the gate) |
| `covered` | examined; nothing material, or finding(s) raised |
| `verified` | finding(s) adversarially checked / node independently confirmed |
| `accepted-out-of-scope` | deliberately excluded — **requires a written reason** |

**Gate:** Phase 05 does not complete while any node is `open` or while the completeness critic still returns new gaps.

## Loop-until-dry

```
seen = {}                      # everything ever surfaced (dedupe key)
dry = 0
while dry < K:                 # K from the complexity tier (Phase 02)
    new = run finders for still-thin branches / critic-named gaps
    fresh = new not in seen
    if fresh is empty: dry += 1; continue
    dry = 0; seen += fresh; verify fresh (Phase 04)
```

Dedupe against `seen`, not against `confirmed` — otherwise refuted items reappear every round and the loop never converges. `log` each round's fresh-count so the tail is visible; if you cap rounds, say so.

## Severity model

| Severity | Bar |
|----------|-----|
| `critical` | exploitable now / data-loss / money-moving / production-breaking; clear repro |
| `high` | serious; reachable; real impact; confirmed |
| `medium` | real but bounded, conditional, or lower-impact |
| `low` | minor / hygiene / defense-in-depth |
| `info` | observation or **positive-confirmation** (something that's correct) |

Match severity to reality; don't inflate to seem thorough or soften to seem clean.

## Report schema (Phase 06 output)

```
# <Target> — clear-the-room report

## Bottom line
<one-paragraph verdict + the single most important thing>

## Confirmed issues   (sorted critical → info, grouped by theme)
- [SEVERITY] <title>
  location: <file:line / node>
  evidence: <quote / command output>
  why it matters: <impact>
  repro/exploit: <concrete steps>   (if applicable)
  recommendation: <fix direction>

## Positive confirmations
- <claimed protections that genuinely hold, with evidence>

## Coverage map   (the "nothing left behind" receipt)
- inventory: N nodes → verified X / covered Y / accepted-out-of-scope Z
- loop rounds run: R (dry after K empty)
- completeness critic: <what it checked, what it found, final clean>

## Considered & ruled out
- <refuted findings, one line each, with the reason>

## Residual unknowns / not fully verified
- <env-heavy checks not run; needs human/runtime verification; explicit caps & drops>

## Suggested triage order
1. ... 2. ... 3. ...
```

## Honesty rules

- Never imply coverage you didn't achieve. State every cap, drop, and skipped check.
- If a check failed, show the output. If a step was skipped, say so.
- State verified things plainly; flag uncertain things as uncertain.
- If the audit overturned an earlier conclusion (including your own), say so and correct it.
