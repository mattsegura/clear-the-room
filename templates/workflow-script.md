# Workflow-tool Script Template

A ready-to-adapt `Workflow` script implementing the clear-the-room fan-out: **review per branch → adversarially verify each high-stakes finding → completeness critic**. Use for L/XL targets (or whenever multi-agent is opted in). Edit `BRANCHES`, the `base` context, and the loop/vote counts to fit the target.

Pass this as the `script` argument to the `Workflow` tool. It runs in the background and returns structured findings you then synthesize (Phase 06).

```javascript
export const meta = {
  name: 'clear-the-room',
  description: 'Exhaustive adversarial audit: per-branch review, refute findings, completeness critic',
  phases: [
    { title: 'Review', detail: 'one finder per branch, reads real evidence' },
    { title: 'Verify', detail: 'independent skeptics refute each high/critical finding' },
    { title: 'Critic', detail: 'completeness critic names what was not examined' },
  ],
}

const TARGET = args?.target ?? 'THE TARGET'   // pass via Workflow `args`
const ROOT = args?.root ?? process_cwd_placeholder

// Each branch = a dimension/subsystem of the coverage tree. Give a precise, disjoint scope.
const BRANCHES = [
  { key: 'branch-a', prompt: `Examine <branch A scope>. Verify <claims>. Find <risks>.` },
  { key: 'branch-b', prompt: `Examine <branch B scope>. ...` },
  // ...one per branch from Phase 01. Always include an adversarial/negative-space branch.
]

const FINDINGS_SCHEMA = {
  type: 'object', additionalProperties: false,
  properties: {
    branch: { type: 'string' },
    summary: { type: 'string' },
    findings: { type: 'array', items: {
      type: 'object', additionalProperties: false,
      properties: {
        id: { type: 'string' },
        title: { type: 'string' },
        severity: { type: 'string', enum: ['critical','high','medium','low','info'] },
        kind: { type: 'string', enum: ['vulnerability','regression','correctness-bug','incomplete','positive-confirmation','observation'] },
        location: { type: 'string' },
        evidence: { type: 'string', description: 'concrete quote / command output proving it' },
        repro: { type: 'string' },
        recommendation: { type: 'string' },
      },
      required: ['id','title','severity','kind','evidence'],
    }},
  },
  required: ['branch','summary','findings'],
}

const VERDICT_SCHEMA = {
  type: 'object', additionalProperties: false,
  properties: {
    finding_id: { type: 'string' },
    verdict: { type: 'string', enum: ['confirmed','refuted','partially-confirmed','needs-info'] },
    confidence: { type: 'string', enum: ['high','medium','low'] },
    corrected_severity: { type: 'string', enum: ['critical','high','medium','low','info'] },
    reasoning: { type: 'string' },
    repro_or_refutation: { type: 'string' },
  },
  required: ['finding_id','verdict','confidence','corrected_severity','reasoning'],
}

const base = `You are clearing the room on: ${TARGET} (root: ${ROOT}).
Explore your branch to the END. Back every finding with a concrete quote / command output / location.
Test the negative space (edge cases, failure modes, the un-happy path). Do NOT trust claims, comments, or the happy path.
Include positive-confirmation findings when a claimed protection genuinely holds. Return ONLY the schema.`

phase('Review')
const LENSES = ['correctness','security','edge-case','reproduce']   // diverse refutation angles
const reviewed = await pipeline(
  BRANCHES,
  (b) => agent(`${base}\n\nBRANCH: ${b.prompt}`, { label: `review:${b.key}`, phase: 'Review', schema: FINDINGS_SCHEMA }),
  (review, b) => {
    if (!review) return null
    const findings = review.findings || []
    const hot = findings.filter((f) => f.severity === 'critical' || f.severity === 'high')
    const rest = findings.filter((f) => f.severity !== 'critical' && f.severity !== 'high').map((f) => ({ ...f, verdict: null }))
    return parallel(hot.map((f, i) => () =>            // diverse lens per skeptic; vote count = how many you spawn
      agent(`${base}\n\nADVERSARIALLY REFUTE this finding via the ${LENSES[i % LENSES.length]} lens. Default to refuted if you cannot reproduce it.\n\n${JSON.stringify(f, null, 2)}`,
        { label: `verify:${b.key}:${f.id}`, phase: 'Verify', schema: VERDICT_SCHEMA })
        .then((v) => ({ ...f, verdict: v })).catch(() => ({ ...f, verdict: null }))
    )).then((verifiedHot) => ({
      branch: review.branch, summary: review.summary,
      findings: [...verifiedHot.filter(Boolean), ...rest],
    }))
  },
)

const branches = reviewed.filter(Boolean)
log(`Reviewed ${branches.length} branches; ${branches.flatMap((b) => b.findings || []).length} findings`)

phase('Critic')
const digest = branches.map((b) =>
  `## ${b.branch}\n${b.summary}\n${(b.findings||[]).map((f) => `- [${f.severity}/${f.kind}] ${f.title} (${f.location||''})${f.verdict ? ` -> ${f.verdict.verdict}/${f.verdict.confidence}` : ''}`).join('\n')}`
).join('\n\n')

const critic = await agent(
  `${base}\n\nYou are the COMPLETENESS CRITIC. Given the branch findings below, name what was NOT examined: an inventory node no finder visited (re-derive the inventory and diff), a claim with no verification, an angle/scenario/failure-mode not run, a cross-cutting risk no branch owns. Each gap = a concrete next check.\n\n${digest}`,
  { label: 'completeness-critic', phase: 'Critic', schema: FINDINGS_SCHEMA },
)

return { branches, critic }
```

## Adaptation notes

- **Vote count** = how many skeptics you spawn per hot finding (1 for M, 3 for L, 3–5 for XL). Each gets a different `LENSES` entry — diversity over redundancy.
- **Barrier vs pipeline**: this uses `pipeline` (no barrier) so each branch verifies as soon as its review lands. Use a `parallel` barrier only when a stage needs ALL prior results (e.g. dedup across the whole finding set before verifying).
- **Loop-until-dry**: for unbounded discovery, wrap the review phase in a `while (dry < K)` loop, deduping fresh findings against a `seen` set (see specs/coverage-and-quality.md).
- **Custom agent types**: pass `{ agentType: 'Explore' }` to `agent()` for read-only finders, or a domain reviewer.
- After the workflow returns, **you** run the contradiction self-verification (Phase 05) on the load-bearing findings — don't ship agent conclusions you haven't spot-proven yourself.
- `args`, `process_cwd_placeholder`: pass the real target/root via the Workflow tool's `args` parameter; scripts can't read `Date.now()`/`Math.random()`/cwd directly.
```
```
