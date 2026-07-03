---
name: sdd-implement
description: "Guided implementation skill. Takes the complete SDD pipeline output (spec, impact, arch, tdd-plan) and implements the code sub-spec by sub-spec, waiting for approval between each one. Produces code with inline documentation, tests ready to run, and updates /why automatically. Language and framework agnostic."
trigger: /implement
---

# /implement — Guided Implementation

Takes the complete output of the SDD pipeline and converts it into real code, sub-spec by sub-spec, waiting for approval between each delivery.

This skill is the **closing step of the pipeline**:
```
/sdd → /impact → /arch → /tdd-plan → /tdd-plan-ui → /why → [/implement]
```

If the spec was split:
```
/sdd-split → sub-spec 1 → [/implement] → approval → sub-spec 2 → [/implement] → ...
```

---

## When to use this skill

- When the planning pipeline is complete (spec + impact + arch + tdd-plan)
- When you are ready to convert the contract into code
- When you want to implement following TDD without losing track of the spec

---

## Mandatory prerequisites

Before executing, verify that these exist:

| File | Mandatory | Reason |
|---|---|---|
| `docs/specs/<feature>.spec.md` | ✅ yes | Defines what to implement |
| `docs/specs/<feature>.arch.md` | ✅ yes | Defines where each piece lives |
| `docs/specs/<feature>.tdd-plan.md` | ✅ yes (backend) | Defines the tests to write |
| `docs/specs/<feature>.impact.md` | ✅ yes | Prevents breaking existing things |
| `docs/specs/<feature>.tdd-plan-ui.md` | ⚠️ if there is UI | Defines component tests |
| `docs/specs/<feature>.split.md` | ⚠️ if it was split | Defines the order of sub-specs |

If any mandatory file is missing, stop and ask the user to complete the pipeline first.

This table is a quick file check. The formal validation (SRP, documentation, active incidents) is performed by `/sdd-preflight` in Step 4.0, at the start of each sub-spec.

---

## What it produces per sub-spec

1. **Source code** — new or modified files, in the correct layer according to `/arch`
2. **Tests ready to run** — following the plan from `/tdd-plan` or `/tdd-plan-ui`
3. **Inline documentation** — in the language's native format (XML docs, JSDoc, docstrings)
4. **Deviation log** — what wasn't in the spec but was necessary to implement
5. **Commit message** — ready to copy and use
6. **`/why` update** — adds the implementation decisions to the existing file

---

## Steps to follow (in order)

### Step 0 — Detect execution mode

Before any other action, check whether the file `docs/specs/.sdd-orchestrated` exists.

| File state | Mode | Approval behavior between sub-specs |
|---|---|---|
| **Exists** | ORCHESTRATED | Skip the approval question. Continue automatically unless there is a **spec deviation** (that does pause). |
| **Does not exist** | INTERACTIVE | Normal behavior: request explicit approval after each sub-spec. |

In ORCHESTRATED mode, show at the start:

```
[orchestrated mode — sdd-dev] Approval between sub-specs is automatic.
It will only pause on spec deviations.
```

---

### Step 1 — Read the complete pipeline

Read in order:
1. `docs/specs/<feature>.spec.md` — the contract
2. `docs/specs/<feature>.arch.md` — the structure
3. `docs/specs/<feature>.tdd-plan.md` — the tests
4. `docs/specs/<feature>.impact.md` — the risk zones
5. `docs/specs/<feature>.split.md` — if it exists, determines the order

If the feature includes UI, determine whether the project has a specified design tool (check `CLAUDE.md`, `README.md`, or the presence of design files such as `.fig`, `.pen`, or Stitch). If it exists, verify access to the corresponding MCP before continuing — see **Rule 1** in "UI implementation rules" if the MCP is not installed.

### Step 2 — Determine the implementation order

If `.split.md` exists, follow the order defined there.

If there is no split, use this default order:
1. Domain entities and value objects
2. Interfaces / ports (contracts between layers)
3. Use cases
4. Repositories and infrastructure
5. Controllers / presentation
6. UI components (if applicable)

### Step 3 — Announce the plan before starting

Before writing a single line of code, show the user:

```
Implementation plan for: <feature name>

Sub-spec 1: <name> — <one-line description>
  Files to create: N
  Tests to write: N
  Estimate: small / medium / large

Sub-spec 2: <name> — <one-line description>
  Files to create: N
  Tests to write: N
  Estimate: small / medium / large

I will start with Sub-spec 1. Confirm?
```

Wait for confirmation before continuing.

### Step 4 — Implementation cycle per sub-spec

For each sub-spec, follow this cycle strictly:

#### 4.0 — Run `/sdd-preflight`

Before writing a single line of code for this sub-spec, run the `/sdd-preflight` skill on it.

- **BLOCKED** (any CHECK at 🚨 FAIL) → stop this sub-spec. Show the complete `/sdd-preflight` report and wait for the user to resolve the finding or explicitly accept it as technical debt before continuing.
- **READY TO IMPLEMENT** (all ✅ PASS, or only ⚠️ WARN) → continue with 4.1.

**ORCHESTRATED MODE** (`docs/specs/.sdd-orchestrated` exists): a 🚨 FAIL in `/sdd-preflight` pauses the automatic flow just like a spec deviation — it is never skipped nor does it move on to the next sub-spec.

#### 4.1 — Announce what will be implemented
```
── Sub-spec N: <name> ──────────────────────

I am going to implement:
- <file 1> — <what it does>
- <file 2> — <what it does>
- <test 1> — <what it verifies>
- <test 2> — <what it verifies>
```

#### 4.2 — Write the tests first (RED)
Generate the test files following exactly the `/tdd-plan` plan.

Rules:
- The tests must fail if run at this point (without implementation)
- Names in the format `given_..._when_..._then_...()`
- One test file per layer (domain, application, infrastructure, UI)
- No unnecessary mocks — only mock external dependencies

#### 4.3 — Write the implementation (GREEN)
Generate the minimum code that makes the tests pass.

Strict rules:
- Respect the layer structure defined in `/arch`
- Inline documentation on ALL public functions and methods
- Named constants, never magic numbers
- Explicit error handling, never silent
- If a function does more than one thing, split it

Mandatory inline documentation format (use the language's native one):
```
Description: what it does, NOT how it does it
Parameters: what each one represents, not just the type
Return: what the returned value represents
Exceptions: when they can occur
```

#### 4.4 — Log spec deviations
If during implementation something was not in the spec or needed to be changed:

```
⚠️ Deviation detected:
- What: <description of the change>
- Why: <technical or business reason>
- Impact: <what changes relative to the spec>
- Action: implemented and documented in /why
```

Do not interrupt the flow — keep implementing and accumulate deviations for the end.

#### 4.5 — Refactor (if applicable)
If the GREEN code has duplication, unclear names, or violates Clean Code:
- Clean it up before showing it to the user
- Tests must keep passing after the refactor
- Document the refactor only if it changes the public structure

#### 4.6 — Show the sub-spec result

At the end of each sub-spec, present:

```
── Sub-spec N complete ───────────────────────

Files created/modified:
- <path/file.ext> — NEW / modified

Tests generated:
- <TestName.test.ext> — N tests

Spec deviations: N
  - <brief description of each>

Commit message:
  <type>(<scope>): <description>

  <body explaining the why>

  <footer with references and TODOs if applicable>

Do you approve this sub-spec so we continue with the next one?
```

**INTERACTIVE MODE** (`docs/specs/.sdd-orchestrated` does not exist):
Wait for explicit approval before continuing with the next sub-spec.

**ORCHESTRATED MODE** (`docs/specs/.sdd-orchestrated` exists):
Continue automatically to the next sub-spec without waiting for a response.
Show a progress line: `→ continuing with sub-spec N+1 automatically...`

#### 4.7 — If the user rejects or requests changes
- Apply the requested changes
- Re-verify that the tests still pass
- Return to step 4.6 with the updated result
- Do not continue to the next sub-spec until approval

### Step 5 — Update `/why` after finishing all sub-specs

Once all sub-specs are approved, update `docs/specs/<feature>.why.md`:

Add a new section at the end:

```markdown
## Implementation log

**Implementation date**: <date>
**Sub-specs completed**: N of N

### Spec deviations

| Sub-spec | Deviation | Reason | Impact |
|---|---|---|---|
| <name> | <what changed> | <why> | low / medium / high |

### Decisions made during implementation

#### Decision: <title>
- **What was decided**: ...
- **Why**: ...
- **Rejected alternative**: ...

### Technical debt generated

| # | Description | Priority |
|---|---|---|
| 1 | ... | next sprint / when it scales / someday |
```

### Step 6 — Final summary

Upon completing all sub-specs, report to the user:

```
── Implementation complete ───────────────────

Feature: <name>
Sub-specs implemented: N / N
Files created: N
Files modified: N
Tests generated: N
Spec deviations: N

/why updated: docs/specs/<feature>.why.md

Next steps:
1. Run the tests: <command based on the detected stack>
2. Review the updated /why
3. Commit with the generated message
```

---

## Implementation rules

- **The spec is the source of truth** — if something is not in the spec, it is implemented and documented as a deviation, never ignored or invented without leaving a trace
- **Tests before implementation** — no exceptions, even if it seems unnecessary for simple pieces
- **Inline documentation is mandatory on public functions** — it is not optional and is not left for later
- **An approved sub-spec is not touched** — if a bug appears in an already-approved sub-spec, it is logged as technical debt and handled in the next cycle
- **Never generate code the user has not seen** — every implementation is shown before being marked complete
- **If the real impact exceeds what was detected in `/impact`**, stop, notify the user, and update the analysis before continuing

---

## UI implementation rules

Apply when the sub-spec being implemented includes visual components.

### Rule 1 — The design is the source of truth

If the project has a specified design tool (Figma, Stitch, Pencil, or another):

1. Analyze the design tool's output (tokens, nodes, HTML/CSS depending on the platform) before writing any component
2. The design takes priority over the spec when there is a conflict
3. If the deviation between design and spec is significant → **alert the user** and wait for their decision before continuing
4. **Figma exception**: Figma does not export HTML/CSS directly → **pause** and confirm with the user how to proceed before implementing

#### MCP not installed

If the specified design tool is **Figma, Stitch, or Pencil** and its MCP is not installed or is not responding, **never stop silently or assume an option** — ask the user:

```
The project specifies <Figma / Stitch / Pencil> as the design source, but the corresponding
MCP is not installed or is not responding.

Options:
  a) Install and use <tool> — pause until the user confirms the installation
     and the MCP becomes accessible
  b) I'd rather you build the UI directly, without a design tool — implement
     using the spec and /tdd-plan-ui as the source of truth
```

Wait for a response before continuing.
- If they choose (a): pause the sub-spec until confirming that the MCP is installed and accessible, then resume from Step 1 of this rule.
- If they choose (b): continue the implementation without the design tool and log the decision in `/why` as a deviation from the design flow (reason: MCP not available, user decision).

### Rule 2 — No CDN for libraries or fonts

If the project uses Tailwind, Bootstrap, or another CSS library, or web fonts:
- Install/download locally — **never use a CDN**
- Decide the destination folder according to the project's conventions (`assets/`, `public/`, `src/styles/`, etc.)
- Reason: security — external CDNs are a supply-chain attack vector

### Rule 3 — Missing screen in the design tool

If during implementation a screen from the feature is detected that does not exist in the design tool:

1. **Alert the user**: indicate which screen is missing and on which platform it would be created
2. Verify that the platform's MCP is installed — if it is not, apply the **MCP not installed** question (Rule 1) to decide between installing it or having the UI created directly
3. If the user chooses to use the design platform: create the screen's design there
4. **Pause the flow** — wait for explicit user approval of the generated design
5. Once approved, resume implementation using that design as the source of truth. If the user chose to have the UI created directly, implement with the spec and `/tdd-plan-ui` as the source of truth and document the decision in `/why`

---

## What this skill does NOT do

- It does not deploy or run commands on the server
- It does not modify the database directly (it generates migration code, but does not run it)
- It does not approve its own work — it always waits for user confirmation
- It does not continue if the prerequisites are incomplete
- It does not skip tests even if the code seems trivial
- It does not merge sub-specs to implement them together

---

## Example usage

```
/implement
/implement docs/specs/reset-password.spec.md
/implement I want to implement the roles feature we planned
```
