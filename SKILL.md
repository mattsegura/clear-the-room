---
name: clear-the-room
description: Exhaustive, tree-structured, adversarial multi-agent audit/exploration that leaves nothing behind. Decompose any target into a coverage tree, fan out subagents scaled to complexity, refute every finding from independent angles, loop until dry, then synthesize an evidence-backed report. Triggers on "clear the room", "clear-the-room", "audit this end to end", "explore exhaustively", "leave nothing behind".
allowed-tools: Agent, Workflow, AskUserQuestion, Read, Bash, Glob, Grep, Write, Edit, TaskCreate, TaskUpdate
---

# Clear the Room

Take any target — a commit, a codebase, a subsystem, a deployment, a research question, a design — and explore it **end to end** until nothing is left behind. The name is the mandate: when you "clear the room," you check every corner, under every rug, behind every door, and you do not trust that a corner is empty until you have independently looked.

This skill is **read + verify** oriented (audit/explore), not implementation. It can optionally hand off to an implement+verify pass at the end (see Phase 07).

## The core idea

Two failure modes destroy audits: **missed corners** (you didn't look there) and **false comfort** (you looked, but believed a plausible-but-wrong conclusion). Clear-the-room is engineered against both:

- Against missed corners → a **coverage tree** with an explicit inventory, **loop-until-dry**, and a **completeness critic** that names what was *not* examined.
- Against false comfort → **adversarial verification** (every finding gets independent skeptics trying to refute it) and **contradiction self-verification** (when agents disagree, or disagree with your own read, you re-prove it with concrete evidence before trusting either).

> Golden rule: **A corner is not clear until an independent check says so. A finding is not real until an independent check fails to kill it.** Default to skepticism; trust evidence, not claims (including the author's, the happy path's, and your own first read).

## Architecture Overview

```
                         ┌───────────────────────────┐
                         │  Target (any scope)        │
                         └────────────┬──────────────┘
   01 SCOPE & DECOMPOSE               │  build the tree + full inventory
                         root ── branch ── leaf (atomic, verifiable)
                                      │
   02 STRATEGY          size fan-out to complexity (S/M/L/XL) · pick engine
                                      │
   03 EXPLORE (fan-out)  ┌───────┬────┴────┬───────┐   one finder per branch,
                         finder  finder   finder  ...  disjoint scopes
                                      │
   04 ADVERSARIAL VERIFY  each leaf finding → N independent skeptics REFUTE
                          (diverse lenses: correctness/security/edge/reproduce)
                                      │
   05 COMPLETENESS        coverage ledger · loop-until-dry · critic names
      (nothing left)      un-examined nodes · self-verify contradictions
                                      │  ── not dry? → back to 03
   06 SYNTHESIZE          roll the tree up → prioritized, evidence-backed report
                          (confirmed / refuted / positive-confirmation + coverage map)
                                      │
   07 HANDOFF (optional)  offer implement+verify pass (disjoint agents, test gates)
```

## Key Design Principles

1. **Tree to the leaves.** Decompose root → branches → leaves until each leaf is *atomic and independently verifiable* (a single file, claim, scenario, edge case, or invariant). You audit leaves, not vibes. See [specs/decomposition-heuristics.md](specs/decomposition-heuristics.md).
2. **Complexity-adaptive.** A 3-file change gets a few finders and single-vote checks; a security audit of a large system gets a deep tree, heavy parallel fan-out, 3–5-vote adversarial panels, and loop-until-dry. Never over- or under-spend. See [phases/02-strategy.md](phases/02-strategy.md).
3. **Nothing left behind.** Maintain an explicit inventory (every changed file / claim / surface / scenario). A node is `covered` only when a check has visited it. Loop until **K consecutive rounds find nothing new**, then run a critic that hunts the *negative space*. See [specs/coverage-and-quality.md](specs/coverage-and-quality.md).
4. **Unbiased / all angles.** Every finding is verified by **independent** agents prompted to *refute* it, using *diverse lenses*, not redundant copies. Test negative/edge/failure scenarios, not just the happy path. See [specs/adversarial-verification.md](specs/adversarial-verification.md).
5. **Self-verify contradictions.** When subagents disagree with each other or with your own prior conclusion, you (the orchestrator) **independently re-prove it** with concrete commands/quotes before trusting either side. This is non-negotiable — it is where audits are won or lost.
6. **Evidence or it didn't happen.** Every finding carries `severity + location (file:line / node) + evidence (quote/command output) + repro`. Distinguish **confirmed**, **refuted**, and **positive-confirmation** (a claimed protection that genuinely holds).
7. **Disjoint fan-out.** Parallel agents own non-overlapping scopes so they never clobber each other; the orchestrator integrates and runs the central gate.

## Orchestration engine selection

| Situation | Engine |
|-----------|--------|
| Multi-agent opted in (ultracode on, "use a workflow", or user asked for orchestration) **or** target is L/XL | **Workflow tool** — pipeline → verify → completeness-critic phases (see [templates/workflow-script.md](templates/workflow-script.md)). Returns structured findings you synthesize. |
| Multi-agent NOT opted in, target is S/M but still benefits from fan-out | **Parallel `Agent` subagents** on disjoint branches (a single message, multiple Agent calls). Always available; no opt-in needed. |
| Trivial / single-fact / one file | **Solo** — just do it; a tree of one node is one read. |

If the target is large and the user has not opted into multi-agent orchestration, briefly say what a workflow would cover and its rough cost, and ask before launching (per the Workflow tool's opt-in rule).

## Execution Flow

```
01 Scope & Decompose   → coverage-tree.md  (root/branches/leaves + inventory + open questions)
02 Strategy            → plan.md           (complexity tier, engine, fan-out sizing, vote counts)
03 Explore (fan-out)   → findings-raw      (one finder per branch, disjoint, structured findings)
04 Adversarial Verify  → findings-verified (each high-stakes leaf refuted by independent skeptics)
05 Completeness        → coverage-ledger   (loop-until-dry; critic names un-examined nodes; contradictions re-proven)
06 Synthesize          → REPORT            (prioritized, evidence-backed; coverage map; residual unknowns)
07 Handoff (optional)  → implement+verify  (only if user opts in; disjoint agents + central test gate)
```

Use a Todo/Task list to track tree nodes from `open → covered → verified`. The room is clear only when every inventory node is `verified` (or explicitly `accepted-as-out-of-scope` with a reason) and the critic returns no new gaps.

## Phase map

| Phase | File | Purpose |
|-------|------|---------|
| 01 | [phases/01-scope-and-decompose.md](phases/01-scope-and-decompose.md) | Bound the target, build the tree, enumerate the full inventory |
| 02 | [phases/02-strategy.md](phases/02-strategy.md) | Size the fan-out to complexity; pick the engine; write the plan |
| 03 | [phases/03-explore-fanout.md](phases/03-explore-fanout.md) | Spawn finders per branch on disjoint scopes; collect findings |
| 04 | [phases/04-adversarial-verify.md](phases/04-adversarial-verify.md) | Refute each finding from independent, diverse angles |
| 05 | [phases/05-completeness.md](phases/05-completeness.md) | Loop-until-dry, completeness critic, self-verify contradictions |
| 06 | [phases/06-synthesize.md](phases/06-synthesize.md) | Roll up the tree into a prioritized, evidence-backed report |
| 07 | [phases/07-handoff.md](phases/07-handoff.md) | Optional implement+verify handoff with test gates |

## Reference Documents

| Document | Purpose | When to use |
|----------|---------|-------------|
| [specs/decomposition-heuristics.md](specs/decomposition-heuristics.md) | How to build the tree for each target type (commit, codebase, system, research, design) | Phase 01 |
| [specs/adversarial-verification.md](specs/adversarial-verification.md) | Refutation lenses, vote thresholds, contradiction self-verify protocol | Phases 04–05 |
| [specs/coverage-and-quality.md](specs/coverage-and-quality.md) | Inventory ledger, loop-until-dry, severity model, report schema | Phases 05–06 |
| [templates/workflow-script.md](templates/workflow-script.md) | Ready-to-adapt Workflow-tool JS (pipeline → verify → critic) | Phase 03 (Workflow engine) |
| [templates/finding-schema.md](templates/finding-schema.md) | Structured finding + verdict JSON schemas for subagents | Phases 03–04 |

## Anti-patterns (do not do these)

- Declaring an area "clean" because a finder returned nothing **once** — re-check or loop.
- Accepting a finding because it's plausible — make a skeptic try to kill it first.
- Trusting a green check/test/claim as proof of coverage — verify the check's *scope* (a passing gate can be a narrowed gate).
- Silent truncation — if you cap depth/breadth/top-N, **say so** and list what was dropped.
- Parallel agents editing overlapping files — partition by disjoint scope.
- Believing your own first read over fresh evidence — re-prove contradictions.
