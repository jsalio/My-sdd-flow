---
name: sdd-dev
description: "Master orchestrator skill. Runs the full SDD pipeline from requirement to implementation in a single command. Asks questions only when strictly necessary: ambiguity in the requirement, spec too large (split decision), or deviations found during implementation. Automatically chains /sdd → /sdd-split? → /impact → /arch → /tdd-plan → /tdd-plan-ui? → /why → /implement. Language and framework agnostic."
trigger: /sdd-dev
---

# /dev — Full Pipeline Orchestrator

Runs the complete SDD pipeline from start to finish with a single command.

Runs on its own whenever it can. Pauses only when there is a decision that only the user can make.

---

## Pipeline it orchestrates

```
/dev "<requirement>"
  │
  ├─ Phase 1: Clarification (max 1 round of questions)
  │
  ├─ Phase 2: /sdd — feature contract
  │     └─ spec too large? → pause → /sdd-split → confirmation
  │
  ├─ Phase 2.5: /security (design mode) — vulnerabilities by design
  │     └─ 🔴 critical finding → pause → resolution → continues
  │
  ├─ Phase 3: /impact — side-effects analysis
  │
  ├─ Phase 4: /arch — architecture
  │
  ├─ Phase 5: /tdd-plan — backend tests
  │     └─ has UI? → /tdd-plan-ui too
  │
  ├─ Phase 6: /why — reason document (initial draft)
  │
  ├─ Phase 7: /implement — implementation sub-spec by sub-spec
  │     └─ spec deviation? → pause → confirmation → continues
  │
  ├─ Phase 7.5: /security (code mode) — implementation audit
  │     └─ 🔴 critical finding → pause → resolution → continues
  │
  └─ Phase 8: Consolidation — a single final document
        └─ deletes intermediate files → generates <feature>.md
```

---

## When the orchestrator pauses

The orchestrator pauses **only** at these 4 moments:

| # | Moment | What it asks | Continues when |
|---|---|---|---|
| 1 | Start — ambiguity in the requirement | Up to 3 questions to close critical gaps | The user responds |
| 2 | After /sdd — spec too large | Proposes a decomposition, asks for confirmation | The user approves the split |
| 3 | /security — 🔴 critical finding (design or code) | Describes the finding, vector, and concrete remediation | The user resolves it or explicitly accepts the risk |
| 4 | During /implement — spec deviation | Describes the deviation, asks for confirmation to continue | The user approves or adjusts |
| 5 | Blocking error — missing prerequisite | Describes what is missing and why it cannot continue | The user provides what is missing |

**In every other case, the orchestrator decides and continues on its own**, documenting its decisions in the corresponding file. The final consolidation (Phase 8) is automatic — it requires no intervention.

---

## Steps to follow (in order)

### Phase 1 — Initial clarification

Before anything else, analyze the received requirement and identify gaps that would prevent writing the contract.

**Golden rule**: only ask if the answer changes the design. If it can be inferred from context or existing code, infer it and document the assumption.

Categories of gaps that justify asking:

| Category | Example of a valid question |
|---|---|
| Ambiguous behavior | "What happens if the user already exists — error or update?" |
| Unbounded scope | "Does the feature include notifications or just registration?" |
| Blocking architectural decision | "Does the project already have authentication implemented, or is it new?" |

**Maximum 3 questions in this phase.** If there are more gaps, prioritize the ones that unblock the overall design.

Clarification format:
```
Before starting, I need to clarify N points:

1. <question with concrete options>
   a) <option A — implication>
   b) <option B — implication>

2. <question with concrete options>
   ...

Answer and I'll start the full pipeline.
```

If there is no ambiguity — proceed directly to Phase 2 without asking anything.

---

### Phase 2 — /sdd

Run the full `/sdd` skill, including Step 3.5 for size validation.

**If the spec is NOT too large:**
→ Continue to Phase 2.5 automatically.
→ Show a one-line summary: `✓ Spec generated: docs/specs/<feature>.spec.md`

**If the spec IS too large:**
→ **PAUSE** — present the proposed decomposition:

```
⚠️ The spec has N signals of excessive size:
- [signal 1]
- [signal 2]

I propose splitting it into X sub-specs:

1. <name> — <description> (independent)
2. <name> — <description> (requires 1)
3. <name> — <description> (independent)

Implementation order: 1 → 2 → 3

Do you confirm this decomposition?
  a) Yes, proceed with this split
  b) Adjust the split (indicate how)
  c) No, implement as a single spec (the risk will be documented)
```

→ Wait for a response. Once confirmed, run `/sdd-split` and generate the sub-specs.
→ Continue to Phase 2.5 with the sub-spec map defined.

---

### Phase 2.5 — /security (design mode)

Run the `/security` skill in design mode on the generated spec.

**If there are no 🔴 critical findings:**
→ Continue to Phase 3 automatically.
→ Show summary: `✓ Security (design): N findings — 🟠 N · 🟡 N · docs/specs/<feature>.security.md`
→ If there are 🟠 high findings, mention them in the summary but do not pause.

**If there are 🔴 critical findings:**
→ **PAUSE** — present each critical finding with its remediation:

```
🚨 Pipeline blocked — N critical finding(s) in the design

SEC-N: <title>
  Vector: <how it could be exploited>
  Remediation: <what to change in the spec>

Options:
  a) Apply the remediations to the spec and continue
  b) Accept the risk — documented as critical security technical debt
```

→ Wait for resolution before continuing to Phase 3.

---

### Phase 3 — /impact

Run the full `/impact` skill.

→ Continue to Phase 4 automatically.
→ Show summary: `✓ Impact analyzed: docs/specs/<feature>.impact.md`
→ If 🔴 critical side-effects are detected, mention them in the summary but do not pause — they are documented and the user will see them in the file.

---

### Phase 4 — /arch

Run the full `/arch` skill.

→ Continue to Phase 5 automatically.
→ Show summary: `✓ Architecture defined: docs/specs/<feature>.arch.md — pattern: <name>`
→ If architecture violations were detected and corrected, mention them in the summary.

---

### Phase 5 — /tdd-plan and /tdd-plan-ui

Automatically determine which skills to run:

| Condition | Skills to run |
|---|---|
| Backend only (no UI in the spec) | `/tdd-plan` only |
| Frontend only (no backend logic) | `/tdd-plan-ui` only |
| Full stack (backend + UI) | Both, conceptually in parallel |

→ Continue to Phase 6 automatically.
→ Show summary: `✓ Test plan generated: N backend tests, N UI tests`

---

### Phase 6 — /why (initial draft)

Generate the draft `/why` document with what is known at this point:
- The context of the change
- The decisions made during planning
- The defined contracts

The document will be completed once `/implement` finishes.

→ Continue to Phase 7 automatically.
→ Show summary: `✓ /why draft created: docs/specs/<feature>.why.md`

---

### Phase 7 — /implement

**Before invoking `/implement`**, create the marker file that activates orchestrated mode:

```
docs/specs/.sdd-orchestrated
```

This tells `sdd-implement` that it should continue between sub-specs automatically without asking the user for approval. Create the file with empty content, or with a line identifying the orchestrator:

```
orchestrator: sdd-dev
```

Run the implementation sub-spec by sub-spec following the `/implement` skill.

`/implement` automatically runs `/sdd-preflight` at the start of each sub-spec (its Step 4.0). A 🚨 FAIL from `/sdd-preflight` pauses orchestrated mode exactly like a spec deviation — see below.

**Behavior based on deviations:**

**No spec deviations:**
→ Implement the full sub-spec.
→ Show the sub-spec summary.
→ Continue to the next sub-spec **automatically** without asking for approval.

**With spec deviations:**
→ **PAUSE** — present the deviation:

```
⚠️ Deviation detected in sub-spec N: <name>

What: <description of the needed change>
Why: <technical reason>
Impact on the spec: <what changes>

Options:
  a) Approve — implement with this deviation and document it in /why
  b) Adjust — indicate how you want to handle it
  c) Reject — find another solution that stays within the spec
```

→ Wait for a response before continuing.
→ Once the deviation is resolved, continue automatically.

Upon completing all sub-specs:
→ Update `/why` with all implementation decisions and deviations.
→ Generate the final commit message.
→ **Delete the marker file** `docs/specs/.sdd-orchestrated`.

---

### Phase 7.5 — /security (code mode)

Run the `/security` skill in code mode on the complete implementation.

**If there are no 🔴 critical findings:**
→ Continue to Phase 8 automatically.
→ Show summary: `✓ Security (code): N findings — 🟠 N · 🟡 N · docs/specs/<feature>.security.md`
→ If there are 🟠 high findings, mention them in the summary but do not pause.

**If there are 🔴 critical findings:**
→ **PAUSE** — present each critical finding with its remediation:

```
🚨 Pipeline blocked — N critical finding(s) in the code

SEC-N: <title>
  Location: <file:line>
  Vector: <how it could be exploited>
  Remediation: <specific change>

Options:
  a) Apply the remediations and re-run /security (code mode)
  b) Accept the risk — documented as critical security technical debt
```

→ Wait for resolution before continuing to Phase 8.

---

### Phase 8 — Consolidation: final document

Once the implementation is complete, consolidate all intermediate artifacts into a single final document and delete the working files.

#### 8.1 — Extract the essentials from each file

Read each file generated during the pipeline and extract only what has lasting value:

| Source file | What is extracted |
|---|---|
| `<feature>.spec.md` | What was built, fixed decisions, data model, API contracts, invariants |
| `<feature>.impact.md` | Critical and high side-effects that were handled, migrations performed |
| `<feature>.arch.md` | Architectural pattern, layer mapping, decisions with reasoning |
| `<feature>.tdd-plan.md` | Tests written per layer with their purpose |
| `<feature>.tdd-plan-ui.md` | UI tests written (if applicable) |
| `<feature>.security.md` | Pending 🟠 and 🟡 findings, accepted security debt, audited categories |
| `<feature>.why.md` | Context of the change, implementation decisions, deviations, technical debt |

This is not copying — it is **synthesizing**. Each section of the final document is a coherent narrative, not a concatenation of files.

#### 8.2 — Write the final document

File name: `docs/specs/<feature>.md`

```markdown
# <Feature Name>

**Date**: <implementation date>
**Status**: Implemented
**Commit**: <commit message used>

---

## What this feature is

<2-3 paragraphs in business language.
What problem it solves, why it was necessary, what value it delivers.
No technical jargon — it must be readable by someone who did not write the code.>

---

## What was built

### Data model
<Final implemented schema with exact types.
Only what was actually created, not what was planned and then changed.>

### API contracts
<Final public endpoints or methods.
Input, output, effects. Only the ones that made it to production.>

### System invariants
<The truths this feature guarantees and that must never be broken.>

---

## How the code is structured

### Architectural pattern
<Name of the pattern and how it applies to this specific feature.>

### Files created / modified

| File | Layer | Responsibility |
|---|---|---|
| `path/file.ext` | domain / application / infra / UI | what it does |

---

## How it is verified

### Backend tests
| Test | Layer | What it verifies |
|---|---|---|
| `test_name()` | domain / application / infra | ... |

### UI tests
| Test | Component | What it verifies |
|---|---|---|
| `test_name()` | Smart / Dumb | ... |

---

## Decisions made and why

<Narrative of the 3-5 most important decisions of the feature.
For each one: what was decided, why, what alternative was rejected.
This is the knowledge that is not in the code.>

---

## Side-effects handled

<List of the relevant impacts that were identified and how they were resolved.
Only the ones that required action — not the ones that turned out to be false positives.>

---

## Technical debt

| # | Description | Impact | When to resolve |
|---|---|---|---|
| 1 | ... | low / medium / high | next sprint / when it scales / someday |

(Empty if no technical debt was generated)

---

## Deviations from the original spec

| What changed | Reason | Impact |
|---|---|---|
| ... | ... | low / medium / high |

(Empty if the implementation followed the spec exactly)
```

#### 8.3 — Delete intermediate files

Once the final document is written, delete:
- `docs/specs/<feature>.spec.md`
- `docs/specs/<feature>.impact.md`
- `docs/specs/<feature>.arch.md`
- `docs/specs/<feature>.tdd-plan.md`
- `docs/specs/<feature>.tdd-plan-ui.md` (if it exists)
- `docs/specs/<feature>.security.md`
- `docs/specs/<feature>.why.md`
- `docs/specs/<feature>.split.md` (if it exists)

What remains in `docs/specs/` is only `<feature>.md`.

---

### Phase 9 — Final pipeline summary

Upon completing the entire pipeline, show:

```
══════════════════════════════════════════
  Full pipeline: <feature name>
══════════════════════════════════════════

Phases completed:
  ✓ Spec
  ✓ Security (design) — N findings
  ✓ Impact
  ✓ Arch
  ✓ TDD Plan backend — N tests
  ✓ TDD Plan UI — N tests  (if applicable)
  ✓ Implementation — N files
  ✓ Security (code) — N findings
  ✓ Consolidation

Final document: docs/specs/<feature>.md
Intermediate files deleted: N

Pauses made: N
  - <reason for each pause>

Spec deviations: N
Technical debt: N items

Commit message:
──────────────────────────────────────────
<type>(<scope>): <description>

<body>

<footer>
──────────────────────────────────────────

Next steps:
  1. Run the tests: <command per stack>
  2. Review docs/specs/<feature>.md
  3. Commit
```

---

## Orchestrator principles

### Decide, don't ask
If the orchestrator can make a reasonable decision based on the project context, it makes it and documents it. It does not ask permission for things it can infer.

### Transparency without friction
Every phase shows a one-line summary when it completes. The user always knows where the pipeline stands without having to read long documents in real time.

### Pauses are exceptions, not the norm
A pause means there is a decision that genuinely requires human judgment. If the orchestrator pauses frequently, something is wrong — either the requirement was too ambiguous or the spec was too large.

### The spec is a contract, not a suggestion
During implementation, the spec is the source of truth. The orchestrator does not improvise functionality. If something is not in the spec and is needed, it pauses and documents — it never invents silently.

---

## What the orchestrator does NOT do

- It does not skip pipeline phases even if the requirement seems simple
- It does not assume the user wants to skip `/tdd-plan` even if the feature is small
- It does not ask more than 3 questions in the initial clarification
- It does not pause to show "progress" — it only pauses when it needs a decision
- It does not generate code without having generated the spec first

---

## Example usage

```
/dev "a service is needed that ingests PDFs and extracts metadata"
/dev "display the user profile"
/dev "create a user account with email and password"
/dev as a user I want to be able to reset my password
```
