---
name: tdd-plan
description: "TDD planning skill. Generates a structured Red/Green/Refactor test plan from the /sdd and /arch specs before writing any implementation code. Defines test cases by layer, names them with intent, and sequences them from simplest to most complex. Language and framework agnostic."
trigger: /tdd-plan
---

# /tdd-plan — Red/Green/Refactor Test Plan

Generates a structured test plan **before writing a single line of implementation**.

This skill is the **fourth step of the pipeline**:
```
/sdd → /impact → /arch → [/tdd-plan] → /why
```

---

## When to use this skill

- After completing `/arch`
- Before starting to code any backend feature
- When you need to know where to start with TDD on a complex feature
- When you want to make sure the tests cover the invariants defined in the spec

---

## What it produces

A `docs/specs/<feature-name>.tdd-plan.md` file with:
- A list of tests ordered from simplest to most complex
- Each test with: expressive name, layer, type, precondition, action, expected result
- Recommended Red/Green/Refactor sequence
- Edge case tests and domain invariants
- What is NOT tested and why

---

## Principles guiding this skill

### TDD is not writing tests afterward
The plan is generated **before** implementing. The test defines the contract, it does not verify it retroactively.

### Red/Green/Refactor cycle
```
RED    → Write the simplest test that can fail
GREEN  → Write the minimum code to make it pass
REFACTOR → Clean up without breaking the tests
```
Repeat. Never skip RED — if the test passes without implementation, the test is wrong.

### Tests as documentation
Each test's name is a sentence that describes the behavior:
- ❌ `test_user()` — says nothing
- ❌ `test_create_user_ok()` — too vague
- ✅ `given_a_valid_email_when_registering_user_then_returns_generated_id()`
- ✅ `when_the_email_already_exists_then_throws_DuplicateEmailException()`

Recommended format: `given_<context>_when_<action>_then_<result>` or its equivalent in the target language.

### Test pyramid
```
        /\
       /  \   E2E — few, slow, brittle
      /----\
     /      \ Integration — some, verify contracts between layers
    /--------\
   /          \ Unit — many, fast, isolated
  /____________\
```
The base is unit tests. Do not invert the pyramid.

---

## Steps to follow (in order)

### Step 1 — Read the pipeline docs

In order:
1. `docs/specs/<feature>.spec.md` — invariants, API contracts, data model
2. `docs/specs/<feature>.arch.md` — layers, modules, contracts between layers
3. `docs/specs/<feature>.impact.md` — affected zones (to know which existing tests to review)

### Step 2 — Identify what to test per layer

#### Domain (pure unit tests)
- Model invariants defined in the spec
- Business rules in entities and value objects
- Domain edge cases
- Domain exceptions

No infrastructure mocks. No database. No HTTP.

#### Application (unit tests with mocks)
- Each use case separately
- Happy path first
- Then error cases and edge cases
- Mock repositories and external interfaces

#### Infrastructure (integration)
- Repositories against a real database (or in-memory)
- Verify that queries return what's expected
- Verify migrations and constraints

#### Presentation (integration or E2E)
- Endpoints: valid request → correct response
- Input validations
- Correct HTTP status codes per case
- Authentication/authorization if applicable

### Step 3 — Generate the list of tests

For each test identify:

| Field | Description |
|---|---|
| **Name** | Sentence describing the behavior (given/when/then format) |
| **Layer** | domain / application / infrastructure / presentation |
| **Type** | unit / integration / E2E |
| **Arrange** | Initial state of the system for this test |
| **Act** | The action performed |
| **Assert** | The exact expected result |
| **Priority** | 1-first iteration / 2-second iteration / 3-nice to have |

### Step 4 — Order the implementation sequence

The correct order for TDD:

1. **Simplest domain tests first** — create the entities with their invariants
2. **Domain edge case tests** — validate the business rules
3. **Use case tests (happy path)** — orchestrate the main flow
4. **Use case tests (errors)** — cover the error paths
5. **Infrastructure tests** — verify that persistence works
6. **Presentation tests** — verify the HTTP contracts

This order guarantees that the domain compiles before attempting to use it.

### Step 5 — Identify invariants as mandatory tests

Every invariant defined in the spec **must have at least one test**. Map them explicitly:

| Spec invariant | Test covering it |
|---|---|
| Invariant #1 | test_name |
| Invariant #2 | test_name |

If an invariant has no assigned test, the plan is incomplete.

### Step 6 — Write the test plan

```markdown
# TDD Plan: <Feature Name>

**Feature**: <one-line description>
**Source spec**: docs/specs/<feature>.spec.md
**Source arch**: docs/specs/<feature>.arch.md
**Date**: <current date>
**Total planned tests**: <number>

---

## Summary
- Domain unit tests: N
- Application unit tests: N
- Integration tests: N
- E2E / presentation tests: N

---

## Invariant coverage

| Invariant | Assigned test |
|---|---|
| ... | ... |

---

## Implementation sequence

### Iteration 1 — Domain (Red/Green/Refactor)

#### Test 1.1
- **Name**: `given_..._when_..._then_...()`
- **Type**: unit
- **Arrange**: <initial state>
- **Act**: <action>
- **Assert**: <expected result>
- **Minimum implementation for GREEN**: <what minimal code makes this test pass>

#### Test 1.2
...

---

### Iteration 2 — Use cases (Red/Green/Refactor)

#### Test 2.1
- **Name**: `given_..._when_..._then_...()`
- **Type**: unit with mocks
- **Arrange**: <initial state + mocks>
- **Act**: <action>
- **Assert**: <expected result>
- **Mocks needed**: <list of dependencies to mock>
- **Minimum implementation for GREEN**: <what minimal code makes this test pass>

---

### Iteration 3 — Infrastructure (integration)

#### Test 3.1
- **Name**: `given_..._when_..._then_...()`
- **Type**: integration
- **Arrange**: <database / services setup>
- **Act**: <action>
- **Assert**: <expected result>

---

### Iteration 4 — Presentation (integration / E2E)

#### Test 4.1
- **Name**: `given_..._when_..._then_...()`
- **Type**: HTTP integration
- **Arrange**: <request + system state>
- **Act**: `METHOD /route` with body/params
- **Assert**: status code + response structure

---

## Second-priority tests
Important tests but not blocking for the first delivery:
- `test_name` — reason it is second priority

## Excluded tests and reason

| Candidate test | Reason for exclusion |
|---|---|
| ... | Out of scope / covered by another test / cost > benefit |

---

## Next step
Continue with `/why` to document the reason for each change before committing.
```

### Step 7 — Persist the plan

1. Name the file: `docs/specs/<feature-kebab-case>.tdd-plan.md`
2. Write the complete plan
3. Confirm to the user with the file path

### Step 8 — Verbal summary to the user

Communicate in text (not in a file):
- How many tests the plan has and in which layers
- The first test to start with (the simplest domain one)
- Whether any spec invariant is especially hard to test
- Reminder to continue with `/why`

---

## Plan rules

- **Never plan a test that cannot fail** — if there is no way for it to fail, it is not a test, it is noise
- **A test verifies one single thing** — if the test name has "and", it's probably two tests
- **Mocks are for external dependencies, not for business logic** — if you mock business logic, the test is worthless
- **Every domain test must be able to run without spinning anything up** — no database, no server, no files
- **If a test requires more than 10 lines of Arrange**, the design probably has a problem — document it as an alert in the verbal summary to the user,
  don't ignore it.

---

## What this skill does NOT do

- It does not write the test code — only the plan
- It does not write the implementation
- It does not cover the frontend — for UI use `/tdd-plan-ui`
- It does not guarantee 100% coverage — it guarantees coverage of the invariants and contracts defined in the spec
- It does not run `/why` — it only references it

---

## Example usage

```
/tdd-plan
/tdd-plan docs/specs/reset-password.spec.md
/tdd-plan I want the test plan for the user roles feature
```
