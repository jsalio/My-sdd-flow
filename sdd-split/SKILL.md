---
name: sdd-split
description: "Spec decomposition skill. Takes an existing spec that is too large or complex and breaks it into smaller, independent, measurable sub-specs. Each sub-spec gets its own pipeline. Use when a spec already exists and grew too large, or when /sdd detected size signals but the user wants to decompose after the fact."
trigger: /sdd-split
---

# /sdd-split — Decomposition of Large Specs

Takes an existing spec that is too large and splits it into independent, measurable sub-specs with explicit dependencies.

This skill can be inserted at any point in the pipeline:
```
/sdd → [/sdd-split] → /impact → /arch → /tdd-plan → /tdd-plan-ui → /why
                ↓
        generates N sub-specs, each with its own pipeline
```

---

## When to use this skill

- The spec was already written but is too large to implement as a single unit
- `/sdd` detected signals of excessive size and the user wants to decompose it afterward
- A feature that looked small grew during planning
- The team cannot estimate the feature because it has too many parts
- A sprint cannot absorb the entire feature

---

## What it produces

- A file `docs/specs/<feature-name>.split.md` with the decomposition map
- N files `docs/specs/<sub-spec-name>.spec.md` — one per sub-spec
- Each sub-spec is a complete contract ready for its own pipeline

---

## Signals of an oversized spec

Evaluate the original spec against these criteria:

| Signal | Threshold | Weight |
|---|---|---|
| Distinct use cases | > 3 | 🔴 high |
| New entities | > 2 | 🔴 high |
| New endpoints | > 4 | 🟠 medium |
| Non-trivially affected layers | > 2 | 🟠 medium |
| Empty "out of scope" section | — | 🟡 warning signal |
| Transitions in the state machine | > 5 | 🟡 warning signal |
| Distinct teams or roles involved | > 1 | 🟡 warning signal |
| Estimated weeks of implementation | > 2 | 🔴 high |

If no signal is detected, inform the user that the spec is an adequate size and does not need decomposition.

---

## Steps to follow (in order)

### Step 1 — Read the original spec

Read `docs/specs/<feature>.spec.md` in full. Identify:
- All use cases mentioned
- All entities involved
- All endpoints defined
- The dependencies between parts of the spec
- Which parts can function independently

### Step 2 — Identify the cutting axes

A cutting axis is a natural line along which the spec can be split without breaking coherence. Look for:

| Cutting axis | Description | Example |
|---|---|---|
| **By entity** | Each new entity is a sub-spec | User, Role, Permission → 3 sub-specs |
| **By use case** | Each main flow is a sub-spec | Registration, Login, Password recovery → 3 sub-specs |
| **By layer** | Backend first, frontend afterward | User API, User UI → 2 sub-specs |
| **By dependency** | What others need goes first | Auth → then the rest |
| **By risk** | The most uncertain part first (spike) | Investigate provider integration → then implement |

Choose the axis that produces the most mutually independent sub-specs.

### Step 3 — Propose the decomposition to the user

Before writing anything, present the proposal:

```
I detected N signals of an oversized spec:
- [signal 1 with detail]
- [signal 2 with detail]

Proposed cutting axis: <by use case / by entity / by layer>

Proposed sub-specs:

1. <sub-spec-1-name>
   Covers: <what functionality>
   Delivers value: yes / no (if no, it's a technical sub-spec)
   Dependencies: none / requires sub-spec N

2. <sub-spec-2-name>
   Covers: <what functionality>
   Delivers value: yes / no
   Dependencies: requires sub-spec 1

3. <sub-spec-3-name>
   Covers: <what functionality>
   Delivers value: yes / no
   Dependencies: independent

Suggested implementation order: 1 → 2 → 3
Relative estimate: sub-spec 1 is the largest, 2 and 3 are similar in size

Do you confirm this decomposition, want to change the cutting axis, or adjust a sub-spec?
```

Wait for confirmation before continuing.

### Step 4 — Write the decomposition map

Once the decomposition is confirmed, create the master file:

```markdown
# SDD Split: <Original Feature Name>

**Original spec**: docs/specs/<feature>.spec.md
**Reason for split**: <detected signals>
**Cutting axis**: <by use case / by entity / by layer>
**Date**: <current date>
**Total sub-specs**: N

---

## Dependency map

Sub-spec 1 (independent)
    └── Sub-spec 2 (requires 1)
            └── Sub-spec 3 (requires 2)
Sub-spec 4 (independent)

---

## Sub-specs

### Sub-spec 1: <name>
- **File**: docs/specs/<sub-spec-1>.spec.md
- **Covers**: <one-line description>
- **Delivers value on its own**: yes / no
- **Dependencies**: none
- **Completion criterion**: <how to know this sub-spec is finished>
- **Pipeline**: /impact → /arch → /tdd-plan → /why

### Sub-spec 2: <name>
- **File**: docs/specs/<sub-spec-2>.spec.md
- **Covers**: <one-line description>
- **Delivers value on its own**: yes / no
- **Dependencies**: sub-spec 1 complete
- **Completion criterion**: <how to know it's finished>
- **Pipeline**: /impact → /arch → /tdd-plan → /tdd-plan-ui → /why

---

## What gets removed from the original spec

List of elements from the original spec that move to sub-specs and are no longer part of the parent spec:
- Use case X → sub-spec 2
- Entity Y → sub-spec 1
- Endpoint Z → sub-spec 3

The original spec remains as a **context document**, not as an active spec.

---

## Recommended implementation order

| Order | Sub-spec | Reason |
|---|---|---|
| 1 | <name> | Independent, unblocks the others |
| 2 | <name> | Requires sub-spec 1, delivers visible value |
| 3 | <name> | Can be implemented in parallel with 2 |
```

### Step 5 — Write each sub-spec

For each confirmed sub-spec, generate a complete `.spec.md` file following the structure of `/sdd`.

Rules for sub-specs:
- Each sub-spec must be implementable in less than 1 week
- Each sub-spec must have a clear, verifiable completion criterion
- If a sub-spec does not deliver value on its own, it must be first in the order (it's the foundation)
- Sub-specs must not duplicate contracts — if two sub-specs need the same entity, the first one defines it and the second one references it

### Step 6 — Persist all files

1. Create `docs/specs/<feature>.split.md` — the master map
2. Create `docs/specs/<sub-spec-N>.spec.md` — one for each sub-spec
3. Mark the original spec as `**Status**: Replaced by split` in its header
4. Confirm to the user with all generated paths

### Step 7 — Verbal summary to the user

Communicate in text (not in a file):
- How many sub-specs were generated and what the implementation order is
- Which sub-spec delivers value fastest (the most visible to the end user)
- Which sub-spec is the most technically risky (the one worth tackling first to validate)
- Which pipeline corresponds to each sub-spec

---

## Decomposition rules

- **Each sub-spec must be independently deployable or at least testable** — if you cannot verify it works without the others, the cut was done wrong
- **Prefer value-based cuts over technical cuts** — "user registration" is better than "user domain layer"
- **Dependencies go in a single direction** — if sub-spec A depends on B and B depends on A, the cut is wrong
- **Maximum 5 sub-specs per split** — if more are needed, there is a deeper scope problem to resolve with the user
- **A sub-spec without a completion criterion is not a sub-spec** — it's a vague task

---

## What this skill does NOT do

- Does not implement any sub-spec
- Does not automatically run the pipeline for any sub-spec
- Does not decide the implementation order without user confirmation
- Does not merge specs that were already split

---

## Example usage

```
/sdd-split
/sdd-split docs/specs/payment-system.spec.md
/sdd-split the notifications spec grew too large, I need to split it
```
