# Phase 02: Strategy

Decide *how hard* to clear the room. Match the effort to the target's breadth, depth, and stakes — neither over- nor under-spend — and pick the orchestration engine.

## Objective

- Classify the target into a complexity tier and derive concrete fan-out parameters.
- Choose the engine (Workflow tool / parallel Agents / solo) per the SKILL.md selection table.
- Write the executable plan that Phases 03–05 follow.

## Execution Steps

### Step 1: Classify complexity

Score the tree on three axes (low/med/high): **breadth** (number of branches/leaves), **depth** (how nested), **stakes** (security, money, data-loss, irreversibility, production).

| Tier | Signal | Finders / branch | Verify votes (high-stakes leaf) | Loop-until-dry | Engine |
|------|--------|------------------|----------------------------------|----------------|--------|
| **S** | ≤ ~5 leaves, low stakes | 1 | 1 | no | parallel Agents or solo |
| **M** | moderate breadth, some stakes | 1–2 | 1–2 | optional (K=1) | parallel Agents or Workflow |
| **L** | broad or high-stakes | 2–3, diverse angles | 3 | yes (K=2) | **Workflow** |
| **XL** | large + high-stakes (security/financial audit) | 3–5, diverse + a dedicated adversarial finder | 3–5, diverse lenses | yes (K=2–3) | **Workflow**, possibly multiple in sequence |

Raise the tier whenever stakes are high even if breadth is small — a one-file change to auth logic is high-stakes.

### Step 2: Pick the engine

- **Workflow tool** when multi-agent is opted in (ultracode on / user asked) **or** tier ≥ L. Use [../templates/workflow-script.md](../templates/workflow-script.md): pipeline (review → adversarial verify) + a completeness-critic phase. It returns structured findings; you synthesize.
- **Parallel `Agent` subagents** when not opted in but fan-out helps (S/M): one Agent per branch on **disjoint scopes**, all in a single message.
- **Solo** for trivial targets.
- If tier ≥ L and the user has not opted into multi-agent orchestration, state briefly what a workflow would cover + rough cost, and ask before launching.

### Step 3: Partition for disjointness

Assign each branch a non-overlapping scope (files/areas) so parallel workers never collide. Note any shared resource that must be created **first** (by you) so workers only read it. The orchestrator owns integration and the central verification gate.

### Step 4: Write the plan

Record: tier, engine, branch→finder assignments (with scopes), verify vote counts, loop-until-dry K, and the central checks you'll run yourself (commands/tests) to self-verify contradictions later.

## Output

- **File**: `plan.md` (or inline for S/M).
- **Contents**: complexity tier + rationale · engine choice · branch/finder assignments with disjoint scopes · vote thresholds · loop K · the orchestrator's own verification commands.

## Next Phase

Proceed to [Phase 03: Explore (fan-out)](03-explore-fanout.md).
