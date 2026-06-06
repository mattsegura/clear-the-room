# Adversarial Verification

How to make findings earn their place by surviving independent attempts to kill them. Used in Phases 04–05.

## When to use

| Phase | Usage |
|-------|-------|
| 04 Adversarial Verify | Refute each high-stakes finding with independent skeptics |
| 05 Completeness | Self-verify contradictions with your own concrete evidence |

## Vote thresholds

| Complexity tier | Votes per high-stakes finding | Kill rule |
|-----------------|-------------------------------|-----------|
| S | 1 (a single skeptical re-read) | refuted → drop |
| M | 1–2 | refuted by majority → drop |
| L | 3 (diverse lenses) | refuted by ≥2 of 3 → drop |
| XL | 3–5 (diverse lenses) | refuted by majority → drop |

Only `critical`/`high` (and decision-changing) findings need the full panel. Lower findings: one skeptical read, then carry as-is.

## Refutation lenses (use diversity, not redundancy)

Give each skeptic a *different* angle so different failure modes surface:

- **correctness** — does the code/claim actually do what's asserted? Trace the logic.
- **security** — can an attacker reach or abuse it? Name the exploit and its preconditions.
- **edge / negative** — boundaries, empty/hostile input, errors, concurrency, ordering, partial failure.
- **reproduce** — construct the literal repro (build the URL, run the command, evaluate the expression) and watch it happen — or fail to.

Three identical refuters catch less than three lenses. Always prompt skeptics to **default to refuted/uncertain** when they cannot reproduce — this counteracts confirmation bias.

## Verdict outcomes

- `confirmed` — survived; keep with corrected severity + repro.
- `refuted` — killed; move to "considered & ruled out" with the one-line reason.
- `partially-confirmed` — real but narrower/lower than claimed; adjust severity/scope.
- `positive-confirmation` — a claimed protection that genuinely holds; report it so the reader knows what's solid.

## Contradiction self-verification protocol (the load-bearing discipline)

Trigger it whenever: two skeptics disagree · a finder contradicts another branch · a result contradicts your own earlier conclusion · something "passed"/"looks fine" and you're about to move on.

Then:
1. **Re-prove it yourself** — run the exact command, read the exact lines, build the exact repro. Do not arbitrate by plausibility or by counting opinions.
2. **Prefer fresh evidence over prior belief** — including your own first read. Audits are won here; your earlier call being wrong is the normal, expected outcome.
3. **Verify the scope of any "pass"** — a green test/check/claim proves only what it actually exercised. Confirm what it covers before treating it as coverage. (A narrowed gate passes loudly.)
4. **Record the resolution** — the truth, the evidence, and what produced the contradiction. That delta is frequently the most important finding in the room.

> If you cannot personally point to the evidence that settles a contradiction, it is not settled — keep digging.
