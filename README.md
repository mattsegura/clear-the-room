# clear-the-room

Exhaustive, tree-structured, adversarial multi-agent **audit / exploration** that leaves nothing behind.

> Clear the room: check every corner, under every rug, behind every door — and don't trust a corner is empty until an independent check says so.

## What it does

Given any target — a commit, a codebase, a subsystem, a deployment, a research question, a design — it:

1. **Decomposes** the target into a coverage tree (root → branches → atomic leaves) with a full inventory.
2. **Sizes** the effort to complexity (S/M/L/XL) and picks the engine (Workflow tool / parallel Agents / solo).
3. **Fans out** finders across every branch, on disjoint scopes.
4. **Adversarially verifies** every high-stakes finding — independent skeptics, diverse lenses, prompted to *refute*.
5. **Loops until dry** and runs a **completeness critic** that names what was *not* examined; **self-verifies contradictions** with concrete evidence.
6. **Synthesizes** a prioritized, evidence-backed report (confirmed / refuted / positive-confirmation + a coverage map + residual unknowns).
7. Optionally **hands off** to an implement+verify pass (disjoint agents, central test gate).

## Usage

Say **"clear the room"** on something:

- `clear the room on commit <sha>`
- `clear the room on the auth subsystem`
- `clear the room on this PR before I merge`
- `audit this end to end / explore exhaustively / leave nothing behind`

The skill is **read + verify** oriented; it only edits code if you opt into the Phase 07 handoff.

## Design guarantees

- **Nothing left behind** — explicit inventory ledger, loop-until-dry, completeness critic on the negative space.
- **No false comfort** — every finding must survive independent refutation; contradictions (including against the orchestrator's own first read, or a green check) are re-proven with concrete evidence.
- **Right-sized** — fan-out scales to breadth/depth/stakes; trivial targets stay cheap.
- **Honest** — caps, drops, and not-fully-verified items are stated; severities match reality.

## Files

| File | Role |
|------|------|
| `SKILL.md` | Entry: methodology, engine selection, phase map |
| `phases/01..07` | The pipeline: scope → strategy → explore → verify → completeness → synthesize → handoff |
| `specs/decomposition-heuristics.md` | How to build the tree per target type |
| `specs/adversarial-verification.md` | Refutation lenses, vote thresholds, contradiction protocol |
| `specs/coverage-and-quality.md` | Inventory ledger, loop-until-dry, severity model, report schema |
| `templates/workflow-script.md` | Ready-to-adapt Workflow-tool fan-out script |
| `templates/finding-schema.md` | Structured finding / verdict / coverage schemas |

Install location: `~/.claude/skills/clear-the-room/` (global — available in every project).
