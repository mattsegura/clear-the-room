# Phase 01: Scope & Decompose

Bound the target precisely, then decompose it into a coverage tree whose leaves are atomic and independently verifiable. This phase produces the map that guarantees nothing gets missed.

## Objective

- Pin the **exact** target and what "end to end" means for it (in/out of scope).
- Build a tree: `root → branches → leaves`. Recurse each branch until leaves are atomic.
- Enumerate a complete **inventory** so coverage can be checked later (you cannot prove "nothing left behind" without the list of everything).
- Surface the **claims** to be tested and the **open questions** to resolve.

## Execution Steps

### Step 1: Bound the target

Write a one-paragraph scope: what is being audited/explored, why, what "done" looks like, and explicit non-goals. If the user's request is ambiguous about scope or stakes, ask 1–2 sharp clarifying questions (target boundary, depth/stakes) before decomposing — not more.

### Step 2: Enumerate the inventory (the "everything" list)

Mechanically list every unit in scope so coverage is measurable. Use the right enumerator for the target type (see [../specs/decomposition-heuristics.md](../specs/decomposition-heuristics.md)):

- **Commit/PR** → `git show --stat <sha>`; every changed file; every claim in the commit message; every new public symbol.
- **Codebase/subsystem** → entry points, routes/endpoints, modules, data flows, external surfaces, trust boundaries.
- **Deployed system** → surfaces, auth boundaries, webhooks, jobs, migrations, config/secrets, third-party integrations.
- **Research question** → sub-questions, claims, sources, assumptions, counter-positions.
- **Design** → requirements, components, states, edge cases, failure modes, non-functional constraints.

Capture the inventory as a checklist. Every item starts `open`.

### Step 3: Build the tree

```
root: <target>
├── branch: <dimension / subsystem / claim-cluster>
│   ├── leaf: <atomic file / claim / scenario / invariant>   [open]
│   └── leaf: ...
├── branch: ...
```

Branches are **dimensions or subsystems** (e.g. tenant-isolation, webhooks, financial-correctness, error-handling — or for research: each sub-question). Leaves are **atomic and verifiable**. Recurse: if a branch is too big for one finder to cover faithfully, split it. Add an explicit branch for **adversarial / negative space** ("what would the author NOT want examined?", "what's the weakening, the regression, the un-tested scenario?").

### Step 4: List claims and open questions

- **Claims**: every assertion to be proven or disproven (the author's stated guarantees, "Verified" lists, design promises). Mark each `to-verify`.
- **Open questions**: unknowns that must be resolved by evidence.

## Output

- **File**: `coverage-tree.md`
- **Location**: a scratch dir for this run (e.g. `.workflow/.scratchpad/clear-the-room-<target>/`), or inline if small.
- **Contents**: scope statement · inventory checklist (all `open`) · the tree · claims list · open questions.

## Next Phase

Proceed to [Phase 02: Strategy](02-strategy.md) to size the fan-out to the tree's breadth/depth/stakes and pick the orchestration engine.
