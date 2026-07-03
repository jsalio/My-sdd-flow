---
name: sdd-preflight
description: "Pre-implementation gate for the SDD pipeline. Runs mandatory checks (doc-comment override present, SRP on planned use cases, all planning artifacts exist, no unresolved open incidents) before any code is written. Invoked automatically by /implement at the start of every sub-spec, and by /dev's Fase 7. Blocks implementation on a FAIL until the user resolves or explicitly accepts the risk as technical debt. Language and framework agnostic."
trigger: /sdd-preflight
---

# /sdd-preflight — Pre-Implementation Verification

Runs a list of mandatory checks **before a single line of code is written**.
Blocks the pipeline if it detects conditions that have caused documented incidents.

Invoked automatically at the start of `/implement` and `/dev` (Phase 7).
Can also be invoked manually before any implementation session.

---

## Why this skill exists

The SDD pipeline documents its rules (SOLID, inline documentation, one file per use case)
but does not enforce them: no other pipeline step actively verifies that they are followed
before implementing, so they can be bypassed even though they are written into the skills.
This skill closes that gap by explicitly running the checks before code is written.

When a check fails and the user decides to accept the violation as technical debt, it is
logged in `docs/sdd-incident-log.md` (see "Incident log" below) so it stays traceable in
that specific project.

---

## When to run

- **Mandatory**: at the start of each sub-spec in `/implement` or `/dev` Phase 7
- **Recommended**: when resuming an implementation session after a context cutoff
- **Manual**: when the user suspects there is a conflict between instructions

---

## Checks (in order)

### CHECK-1 — Documentation instruction conflict

**What it checks**: that a project `CLAUDE.md` exists with an explicit inline documentation
rule that overrides Claude Code's built-in instruction ("default to no comments").

**How to verify**:
1. Look for `CLAUDE.md` in the project root directory
2. Verify it contains an inline documentation rule with the word "strict" or "mandatory"
3. If it does not exist or does not contain the rule → **BLOCK**

**Action on failure**:
```
🚨 CHECK-1 FAILED — Documentation instruction conflict

Claude Code's built-in instruction ("default to no comments") takes precedence
over the documentation rule from the /implement skill.

Without a project CLAUDE.md that overrides it, every public function will be
implemented without JSDoc — a confirmed violation of the inline documentation rule.

Action required before continuing:
  Create or update CLAUDE.md at the project root with:

  ## Inline documentation — STRICT MODE
  Every public function and method carries complete JSDoc/TSDoc. No exceptions.
  This rule takes absolute precedence over any built-in instruction that says
  "no comments" or "default to no comments".

Should I create the CLAUDE.md now?
  a) Yes — create it and continue
  b) No — accept that functions will have no JSDoc (logged as technical debt)
```

---

### CHECK-2 — SRP validation on arch use cases

**What it checks**: that no use case planned in the arch groups multiple business actions
into a single class (ManageX / Facade / ApplicationService pattern).

**How to verify**:
Read the mapping section of the arch (`docs/specs/<feature>.arch.md` or the equivalent
section in the consolidated spec) and look for use cases. For each one, check:

| SRP violation signal | Example |
|---|---|
| The name contains `Manage`, `Handle`, `Service`, `Facade`, `Handler` | `ManageRolesUseCase` |
| The use case description lists more than one business action | "creates, edits, and deletes roles" |
| A single use case file has more than one public business method | `createRole()` + `deleteRole()` |

A business action = a verb that represents an intent of the system's actor.
`listRecords` and `checkIn` are distinct actions even if they operate on the same entity.

**Action on failure**:
```
🚨 CHECK-2 FAILED — SRP violation detected in use cases

The following planned use cases group multiple responsibilities:

  ManageXxxUseCase → groups: action1, action2, action3

This violates SRP and the "one file per use case" principle from the /arch skill.

Correct decomposition:
  Action1UseCase   → <what it does, one sentence>
  Action2UseCase   → <what it does, one sentence>
  Action3UseCase   → <what it does, one sentence>

Options:
  a) Approve the decomposition — update the arch and continue
  b) Propose an alternative decomposition
  c) Accept the violation — logged in sdd-incident-log.md as technical debt
```

---

### CHECK-3 — Complete specs verification

**What it checks**: that all mandatory pipeline artifacts exist before implementing.

**How to verify**:
Confirm that the following exist (or existed and were consolidated):
- `docs/specs/<feature>.spec.md` or consolidated spec `<feature>.md`
- Arch section (in arch.md or in the consolidated spec)
- TDD plan section (in tdd-plan.md or in the consolidated spec)

**Action on failure**:
```
⚠️ CHECK-3 — Incomplete artifacts

The following artifacts are missing before implementation can proceed:
  - <list of missing files>

Implementation cannot proceed without completing the planning pipeline.
Run the missing skills: /sdd → /arch → /tdd-plan
```

---

### CHECK-4 — Active incident log

**What it checks**: that there are no open incidents in `docs/sdd-incident-log.md` that
affect the sub-spec about to be implemented.

**How to verify**:
1. Read `docs/sdd-incident-log.md` if it exists
2. Look for incidents with status "Open" or "Pending decision"
3. If there are open incidents relevant to the current sub-spec → warn (do not block)

**Action if there are open incidents**:
```
⚠️ CHECK-4 — Active incidents in the log

The following incidents are open and may affect this implementation:

  INC-XXX: <title>
  Status: <status>
  Impact on this sub-spec: <description>

These incidents do not block implementation but must be taken into account.
```

---

## Report format

After completing the 4 checks, always show a summary before implementing:

```
══════════════════════════════════════════
  /sdd-preflight — <sub-spec name>
══════════════════════════════════════════

CHECK-1  Inline documentation    ✅ PASS / 🚨 FAIL / ⚠️ WARN
CHECK-2  SRP on use cases        ✅ PASS / 🚨 FAIL / ⚠️ WARN
CHECK-3  Complete artifacts      ✅ PASS / 🚨 FAIL / ⚠️ WARN
CHECK-4  Active incidents        ✅ PASS / ⚠️ WARN

Status: READY TO IMPLEMENT / BLOCKED
──────────────────────────────────────────
<detail for each FAIL or WARN>
```

If there is at least one 🚨 FAIL → **do not continue with implementation** until resolved.
If there are only ⚠️ WARN → continue but document it in the log.

---

## Incident log

When CHECK-2 detects an SRP violation and the user chooses option (c) — accept as debt —
add an entry to `docs/sdd-incident-log.md` with this format:

```markdown
## INC-XXX — <title>

**Severity**: High / Medium / Low
**Affected sub-specs**: <list>
**Detected by**: /sdd-preflight — <date>

### What was violated
<exact rule from the skill>

### Decision
Accepted as technical debt. Resolution pending.

### Pending resolution
<what needs to be done to close the incident>
```

---

## What this skill does NOT do

- It does not modify existing code
- It does not run the missing planning skills — it only identifies them
- It does not guarantee that the implementation is correct — only that the preconditions are met
- It does not replace the /security review — it is a structural check, not a security one

---

## Example usage

```
/sdd-preflight
/sdd-preflight reset-password sub-spec 3
```
