---
name: sdd
description: "Spec-Driven Development workflow. Turns a feature idea or user story into a formal SDD contract (data model, API contracts, invariants, UI state machine, SOLID principles, public API documentation) and persists it to docs/specs/. Use when the user wants to plan a new feature before coding. Language and framework agnostic."
trigger: /sdd
---

# /sdd — Spec-Driven Development

Converts a feature idea or user story into a formal SDD contract and persists it to `docs/specs/`.

This skill is the **entry point of the pipeline**. Its output is consumed by:
- `/impact` — side-effects analysis
- `/arch` — architectural decisions
- `/tdd-plan` — Red/Green/Refactor test plan
- `/why` — documentation of the reason for the change

---

## When to use this skill

- The user brings a feature idea, user story, or requirement
- The user says "I want to build X" before starting to code
- The user wants to plan before implementing

## What it produces

A file `docs/specs/<feature-name>.spec.md` with:
- Data model (schema with exact types)
- API contracts (inputs, outputs, effects, errors)
- System invariants
- SOLID principles applicable to the feature
- Expected documentation for public functions
- Clean Code signals to respect
- Frontend state machine (if applicable)
- Explicit out-of-scope items
- Next steps in the pipeline (`/impact`, `/arch`, `/tdd-plan`, `/why`)

---

## Steps to follow (in order)

### Step 1 — Read the current state of the project

Before asking any question, read:
- `CLAUDE.md` if it exists (project architecture and conventions)
- `README.md` if it exists (general project context)
- Files relevant to the requested feature (models, existing endpoints, UI components)

This enables contextualized questions instead of generic ones.

### Step 2 — Extract what is already defined

From the idea or user story, identify:
- **Fixed decisions**: what the user has already decided (technology, behavior, scope)
- **Gaps**: what is missing to be able to write the contract

Categories of gaps to look for:

| Category | Typical questions |
|---|---|
| **Data model** | What entities? What fields? Relationships? Where is it persisted? |
| **Behavior** | What happens in each use case? And at the edges? |
| **Integration** | Which existing endpoints/functions change? What could break? |
| **UI/UX** | What does the user see? How do they navigate? Optimistic state? |
| **Scope** | What is explicitly left out? |
| **Principles** | Which SOLID principles are most critical here? Is there a risk of violating SRP or DIP? |

### Step 3 — Ask questions to close the gaps

Maximum 4 questions at a time using `AskUserQuestion`.

Rules:
- Only ask what changes the design of the contract
- Do not ask things that can be inferred from existing code
- Each question must have concrete options, not open-ended ones
- If there is a question that unblocks all the others, ask it first

### Step 3.5 — Validate spec size before writing it

Before writing the contract, evaluate whether the feature is too large to be implemented as a single unit. Count the following signals:

| Signal | Threshold | Weight |
|---|---|---|
| Distinct use cases | > 3 | 🔴 high |
| New entities | > 2 | 🔴 high |
| New endpoints | > 4 | 🟠 medium |
| Layers affected non-trivially | > 2 | 🟠 medium |
| Empty "out of scope" section | — | 🟡 warning signal |
| Transitions in the state machine | > 5 | 🟡 warning signal |
| Distinct teams or roles involved | > 1 | 🟡 warning signal |

**Decision rule:**
- 1 🔴 signal → propose decomposition
- 2 or more 🟠/🟡 signals → propose decomposition
- None → continue to Step 4 normally

**If the spec is too large:**

1. Stop writing the contract
2. Tell the user how many signals were detected and which ones
3. Propose a decomposition into sub-specs with this format:

```
This feature has N signals of excessive size:
- [signal 1]
- [signal 2]

I propose splitting it into X independent sub-specs:

Sub-spec 1: <name> — <what it covers in one line>
Sub-spec 2: <name> — <what it covers in one line>
Sub-spec 3: <name> — <what it covers in one line>

Dependencies between sub-specs:
- Sub-spec 2 requires Sub-spec 1 to be complete (reason)
- Sub-spec 3 is independent

Do you confirm this decomposition or would you rather adjust it?
```

4. Wait for user confirmation before continuing
5. Once confirmed, run `/sdd-split` to generate the sub-specs
6. If the user prefers to continue with the full spec, explicitly document the risk in the "Out of scope" section

**Note**: use `/sdd-split` if the spec was already written and was found to be too large after the fact.

---

### Step 4 — Write the SDD contract

With all decisions made, generate the spec with this structure:

````markdown
# SDD Spec: <Feature Name>

**Feature**: <one-line description>
**User story**: <original story>
**Status**: Draft
**Date**: <current date>
**Next in pipeline**: /impact → /arch → /tdd-plan → /why

---

## Fixed decisions

| Decision | Value | Reason |
|---|---|---|
| ... | ... | ... |

## Data model
Schema with exact types. Include relevant constraints, relationships, and indexes.
Indicate whether it is a new entity or a modification of an existing one.

### Model invariants
Numbered list. Truths that are never broken.
1. ...

## API contracts
For each endpoint or public method:

### `METHOD /path` or `MethodName()`
- **Params / body**: exact types
- **Response**: exact structure
- **EFFECT**: what changes in the system
- **ERRORS**: HTTP code + message

## Generation / special logic
Section for non-trivial logic (background jobs, async generation, complex calculations).
Omit if not applicable.

## Applicable SOLID principles

| Principle | Concrete application | Risk if violated |
|---|---|---|
| SRP | ... | ... |
| OCP | ... | ... |
| LSP | ... | ... |
| ISP | ... | ... |
| DIP | ... | ... |

Only include the principles that actually apply. Do not force all 5.

## Expected documentation for public functions
For each public function/method to be created or modified, in the language's native format
(XML docs for C#, JSDoc for TypeScript/JavaScript, docstrings for Python, etc.).

Always include:
- Description of what the function does, NOT how it does it
- Each parameter: what it represents, not just its type
- Return value: what the result represents
- Possible exceptions or errors: when they occur

## Clean Code signals to respect

- [ ] Variable/function names express intent, not implementation
- [ ] Functions do ONE thing only
- [ ] No magic numbers — use named constants
- [ ] Explicit error handling, not silent
- [ ] <add feature-specific signals>

## Frontend state machine
Only if there is UI involved.

Possible states: ...
Transitions: ...
Optimistic state: yes / no

## System invariants

| # | Invariant |
|---|---|
| 1 | ... |

## Impact on existing files
Preliminary table (detailed in /impact):

| File | Change | Layer |
|---|---|---|
| ... | NEW / modified / unchanged | domain / application / infrastructure / UI |

## Out of scope (explicit)
- ...

---

## Next steps in the pipeline
1. `/impact` — analyze side-effects and affected areas in detail
2. `/arch` — confirm or define the architectural structure for this feature
3. `/tdd-plan` — generate a Red/Green/Refactor plan
4. `/why` — document the reason for each relevant change
````

### Step 5 — Persist the spec

1. Create `docs/specs/` if it does not exist
2. Name the file: `docs/specs/<feature-kebab-case>.spec.md`
3. Write the complete contract
4. Confirm to the user with the file path

### Step 6 — Summary of key design decisions

At the end, communicate to the user (in text, not in a file):
- The 2-3 most important architectural decisions
- The most critical SOLID principles for this feature
- Any relevant trade-off they should know about
- Reminder to continue with `/impact`

---

## What this skill does NOT do

- Does not generate implementation code
- Does not modify existing project files (only creates the spec)
- Does not assume the user wants to implement immediately
- Does not invent decisions when there is a gap — always asks
- Does not run `/impact`, `/arch`, `/tdd-plan`, or `/why` — only references them

---

## Example usage

```
/sdd I want to add authentication with Google OAuth
/sdd User story: as an admin I need to be able to view usage metrics
/sdd feature: export conversations to PDF
/sdd as a user I want to be able to reset my password by email
```
