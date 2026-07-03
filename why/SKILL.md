---
name: why
description: "Change documentation skill. Documents the reason, context, and intent behind every relevant code change before committing. Produces a structured changelog entry and commit message. Connects the implementation back to the original spec. Language and framework agnostic."
trigger: /why
---

# /why — Change Reason Documentation

Documents **why** each relevant change was made before committing.

This skill is the **last step of the pipeline**:
```
/sdd → /impact → /arch → /tdd-plan → /tdd-plan-ui → [/why]
```

---

## When to use this skill

- Before committing a complete feature
- When you modify existing code and want to leave traceability
- When the change isn't obvious and someone (or you, six months from now) will ask "why is this like this?"
- When you close a Red/Green/Refactor cycle and want to record the decision

---

## Why the "why" matters

The code says **what** the system does.
The tests say **how** it behaves.
The commits say **when** it changed.
The `/why` says **why** the change was necessary.

Without the why, the knowledge dies with whoever wrote it.

---

## What it produces

1. A `docs/specs/<feature-name>.why.md` file with:
   - Context of the change (what problem it solves)
   - Decisions made during implementation and their reason
   - Rejected alternatives
   - Technical debt generated (if applicable)
   - Reference to the original spec

2. A structured commit message ready to use

---

## Steps to follow (in order)

### Step 1 — Read the complete feature pipeline

In order:
1. `docs/specs/<feature>.spec.md` — the original contract
2. `docs/specs/<feature>.arch.md` — the architectural decisions
3. `docs/specs/<feature>.impact.md` — the identified side-effects
4. `docs/specs/<feature>.tdd-plan.md` and/or `.tdd-plan-ui.md` — the test plan

The goal is to understand what was planned in order to compare it with what was implemented.

### Step 2 — Identify the changes made

Ask the user or read the code to identify:
- What files were created?
- What files were modified?
- What was implemented exactly?
- Was there any deviation from the original spec? Why?

### Step 3 — Extract the decisions made during implementation

During implementation, decisions always come up that weren't in the spec:
- "I used X instead of Y because..."
- "I split this into two functions because..."
- "I didn't implement Z from the spec because in practice..."
- "I found that the arch's approach didn't work because..."

These decisions are the most valuable to document — they're the ones that disappear if not recorded.

### Step 4 — Identify the technical debt generated

If shortcuts were taken or things were left pending during implementation, document them explicitly:
- What was left temporarily hardcoded?
- What validation was skipped due to time constraints?
- What refactor was left pending?
- What edge case wasn't covered?

Undocumented debt is the most dangerous kind.

### Step 5 — Write the /why document

```markdown
# Why: <Feature Name>

**Feature**: <one-line description>
**Source spec**: docs/specs/<feature>.spec.md
**Implementation date**: <date>
**Author**: <name if known>

---

## Context

### What problem does this change solve?
<Explanation in business language, not technical.
Why was it necessary? What happened before this change?>

### Why now?
<What triggered it: user requirement, bug, technical debt, business change>

---

## Implementation decisions

For each relevant decision made during implementation:

### Decision: <short title>
- **What was decided**: ...
- **Reason**: ...
- **Rejected alternative**: ...
- **Consequence**: ...

---

## Spec deviations

If the implementation differs from the original spec, document it here:

| Spec element | Planned | Implemented | Reason for change |
|---|---|---|---|
| ... | ... | ... | ... |

(Empty if the implementation followed the spec exactly)

---

## Technical debt generated

| # | Description | Impact | Priority to resolve |
|---|---|---|---|
| 1 | ... | low / medium / high | next sprint / when it scales / someday |

(Empty if no technical debt was generated)

---

## Modified files

| File | Type of change | Reason |
|---|---|---|
| ... | NEW / modified / deleted | ... |

---

## Tests added

| Test | Layer | What it covers |
|---|---|---|
| `test_name()` | domain / application / UI | ... |

---

## References
- Spec: `docs/specs/<feature>.spec.md`
- Impact: `docs/specs/<feature>.impact.md`
- Arch: `docs/specs/<feature>.arch.md`
- TDD Plan: `docs/specs/<feature>.tdd-plan.md`
- Issue / ticket: <link if any>
```

### Step 6 — Generate the commit message

Structured commit format:

```
<type>(<scope>): <short description in imperative>

<body — what changed and why, not how>

<footer — references to tickets, breaking changes, debt>
```

**Valid types:**
| Type | When to use it |
|---|---|
| `feat` | New functionality |
| `fix` | Bug fix |
| `refactor` | Change that neither adds functionality nor fixes a bug |
| `test` | Adds or modifies tests |
| `docs` | Documentation only |
| `chore` | Configuration, dependencies, maintenance tasks |

**Message rules:**
- First line, maximum 72 characters
- The body explains the **why**, not the **what** (the diff already shows the what)
- If there are breaking changes, indicate `BREAKING CHANGE:` in the footer
- If there is technical debt, indicate `TODO:` in the footer

**Example of a well-written commit:**
```
feat(auth): add password recovery by email

The user had no way to recover access if they forgot their password.
A single-use token flow with a 1-hour expiration was implemented.
Chose a database token over JWT to allow manual invalidation.

Closes #42
TODO: add rate limiting to the token request endpoint
```

### Step 7 — Persist the document

1. Name the file: `docs/specs/<feature-kebab-case>.why.md`
2. Write the complete document
3. Show the commit message ready to use
4. Confirm to the user with the file path

### Step 8 — Verbal summary to the user

Communicate in text (not in a file):
- Whether there were significant deviations from the original spec
- The most critical pending technical debt
- The generated commit message to copy directly
- Confirmation that the pipeline is complete

---

## Document rules

- **The why is mandatory, the how is optional** — if you only describe what changed, you're not documenting the reason
- **Rejected alternatives are as valuable as the decision made** — documenting why X was NOT done prevents someone from trying it again
- **Undocumented technical debt does not exist** — if it isn't written down, no one will resolve it
- **An undocumented spec deviation is a future bug** — someone will "fix" it thinking it was a mistake

---

## What this skill does NOT do

- It does not make the commit automatically
- It does not modify the code
- It does not check whether the code complies with the spec (that's the developer's responsibility)
- It does not replace a code review

---

## Complete pipeline

Upon completing `/why`, the feature has:

| Document | Content |
|---|---|
| `<feature>.spec.md` | What will be built and why |
| `<feature>.impact.md` | What might break |
| `<feature>.arch.md` | Where the code lives and how it connects |
| `<feature>.tdd-plan.md` | How the backend is verified |
| `<feature>.tdd-plan-ui.md` | How the frontend is verified (if applicable) |
| `<feature>.why.md` | Why it was done this way |

---

## Example usage

```
/why
/why docs/specs/reset-password.spec.md
/why I finished the roles feature, I need to document it before the commit
```
