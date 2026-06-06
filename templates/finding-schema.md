# Finding & Verdict Schemas

The fixed shapes finders and skeptics return so verification, coverage, and synthesis stay mechanical. Used in Phases 03–04 (give these to every subagent). With the `Workflow` tool, pass them as the `schema` option so output is validated automatically; with parallel `Agent` calls, paste the schema into the prompt and ask for JSON only.

## Finding (returned by finders, Phase 03)

```jsonc
{
  "branch": "tenant-isolation",            // which tree branch this came from
  "summary": "one-line assessment of the branch",
  "findings": [
    {
      "id": "TI-1",                        // stable id within the branch
      "title": "short, specific",
      "severity": "critical|high|medium|low|info",
      "kind": "vulnerability|regression|weakened-gate|correctness-bug|incomplete|positive-confirmation|observation",
      "location": "path/file.ts:123  (or node / claim id)",
      "evidence": "concrete quote OR command output that PROVES it — no evidence, not a finding",
      "repro": "exact steps / literal input / command to reproduce (if applicable)",
      "recommendation": "fix direction (optional at find time)"
    }
  ]
}
```

Rules for finders: every finding needs `evidence`. Include `positive-confirmation` for protections that genuinely hold. Use `observation` for things worth noting that aren't defects. Explore the branch to the end before returning.

## Verdict (returned by skeptics, Phase 04)

```jsonc
{
  "finding_id": "TI-1",
  "verdict": "confirmed|refuted|partially-confirmed|needs-info",
  "confidence": "high|medium|low",
  "corrected_severity": "critical|high|medium|low|info",   // may differ from the finder's
  "reasoning": "why it holds or fails, citing the evidence you re-read",
  "repro_or_refutation": "the literal repro that confirms it, or the proof it doesn't hold"
}
```

Rules for skeptics: try to **refute**. Default to `refuted`/`needs-info` if you cannot reproduce. Re-read the actual evidence; do not take the finder's word. Apply your assigned lens (correctness / security / edge / reproduce).

## Coverage node (the inventory ledger, Phases 01 & 05)

```jsonc
{
  "node": "apps/web/app/api/pwa/chat/route.ts",   // file / claim / scenario / invariant
  "branch": "tenant-isolation",
  "status": "open|covered|verified|accepted-out-of-scope",
  "reason": "required only when accepted-out-of-scope"
}
```

The room is clear only when no node is `open` and the completeness critic returns no new gaps.
