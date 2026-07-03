---
name: tdd-plan-ui
description: "TDD planning skill for frontend UI. Generates a structured test plan for UI components based on the smart/dumb pattern, state transitions, and user interactions. Use when the spec is UI-only or when the backend pipeline already has /tdd-plan and the frontend needs its own plan. Framework agnostic (Angular, React, Vue, etc.)."
trigger: /tdd-plan-ui
---

# /tdd-plan-ui — Test Plan for Frontend

Generates a structured test plan for UI components **before writing a single line of implementation**.

This skill can be used in two ways:

**As part of the full pipeline** (spec has backend + frontend):
```
/sdd → /impact → /arch → /tdd-plan → [/tdd-plan-ui] → /why
```

**As an independent pipeline** (spec is UI-only):
```
/sdd → /impact → /arch → [/tdd-plan-ui] → /why
```

---

## When to use this skill

- When the feature has UI components that need tests
- When the spec is exclusively frontend
- When you want to cover user interactions, visual states, and contracts with the backend
- After completing `/arch` (to know the proposed component structure)

---

## What it produces

A file `docs/specs/<feature-name>.tdd-plan-ui.md` with:
- Classification of each component as Smart or Dumb
- Test plan per component ordered from simplest to most complex
- User interaction tests
- Visual state tests (loading, error, empty, success)
- Contract tests with services/stores
- What is NOT tested and why

---

## Principles guiding this skill

### Smart vs Dumb (Container vs Presentational)

**Dumb (Presentational)**
- Receives data via props/inputs
- Emits events but does not make decisions
- Does not know about services, stores, or HTTP
- Easy to test: given input X → renders Y

**Smart (Container)**
- Connected to services, stores, or HTTP
- Orchestrates dumb components
- Handles state and side effects
- Test the contract with its dependencies (mock services)

Rule: **test dumb first, smart afterward**.

### States every UI component must cover

```
IDLE     → initial state, no interaction
LOADING  → waiting for async response
SUCCESS  → operation completed successfully
ERROR    → something went wrong, show feedback
EMPTY    → no data to display
```

Not all of these apply to every component, but they must be explicitly evaluated.

### UI tests as behavior specification
The test name describes what the user experiences:
- ❌ `test_button()`
- ❌ `test_render_ok()`
- ✅ `given_the_form_is_empty_when_the_user_submits_then_shows_validation_errors()`
- ✅ `given_the_list_has_no_items_then_shows_empty_state_message()`

### What NOT to test in UI
- Implementation details (CSS class names, internal DOM structure)
- Visual styles (color, size, position)
- Business logic — that lives in the backend or in services, not in components
- Does not cover snapshot testing or visual testing — these are complementary,
  not replacements for the behavior tests in this plan

---

## Steps to follow (in order)

### Step 1 — Read the pipeline docs

In order:
1. `docs/specs/<feature>.spec.md` — frontend state machine, API contracts
2. `docs/specs/<feature>.arch.md` — proposed component structure
3. `docs/specs/<feature>.impact.md` — existing components affected

### Step 2 — Classify each component

For each component in the feature, determine:

| Component | Type | Responsibility | Dependencies |
|---|---|---|---|
| ComponentName | Smart / Dumb | what it does | services / stores / inputs |

### Step 3 — Identify states per component

For each component, map which visual states it has:

| Component | IDLE | LOADING | SUCCESS | ERROR | EMPTY |
|---|---|---|---|---|---|
| ComponentName | ✅/❌ | ✅/❌ | ✅/❌ | ✅/❌ | ✅/❌ |

Each ✅ means that state must have at least one test.

### Step 4 — Identify user interactions

For each component, list the actions the user can perform:
- Button clicks
- Form input
- Navigation
- Scroll / hover (only if they have logic)
- Relevant keyboard events

Every interaction with an observable consequence is a candidate test.

### Step 5 — Generate the list of tests

Order from simplest to most complex:
1. Basic render tests (dumb components with minimal inputs)
2. Visual state tests (loading, error, empty)
3. Interaction tests (clicks, inputs, forms)
4. Contract tests with services (smart components with mocks)
5. Integration tests between components (if applicable)

### Step 6 — Write the test plan

```markdown
# TDD Plan UI: <Feature Name>

**Feature**: <one-line description>
**Source spec**: docs/specs/<feature>.spec.md
**Date**: <current date>
**UI Framework**: <detected from the project>
**Total planned tests**: <number>

---

## Summary

- Dumb components: N (unit render tests)
- Smart components: N (tests with service mocks)
- Integration tests between components: N

---

## Component classification

| Component | Type | Responsibility | Dependencies |
|---|---|---|---|
| ... | Smart / Dumb | ... | ... |

---

## Plan by component

### <ComponentName> — Dumb

**States to cover**: IDLE, EMPTY (example)

#### Test 1.1
- **Name**: `given_..._when_..._then_...()`
- **Type**: unit render test
- **Arrange**: `input = { ... }`
- **Act**: render the component
- **Assert**: <what should appear in the DOM>

#### Test 1.2 — Empty state
- **Name**: `given_there_are_no_items_then_shows_empty_message()`
- **Type**: unit render test
- **Arrange**: `items = []`
- **Act**: render the component
- **Assert**: "No results" text visible

#### Test 1.3 — Interaction
- **Name**: `when_the_user_clicks_delete_then_emits_event_with_id()`
- **Type**: unit interaction test
- **Arrange**: component rendered with item
- **Act**: click on delete button
- **Assert**: event emitted with `{ id: 'x' }`

---

### <ComponentName> — Smart

**States to cover**: LOADING, SUCCESS, ERROR

#### Test 2.1 — Happy path
- **Name**: `given_the_service_returns_data_then_renders_the_list()`
- **Type**: unit test with mock
- **Arrange**: service mock returns `[item1, item2]`
- **Act**: initialize the component
- **Assert**: list rendered with 2 items
- **Mocks needed**: `ServiceName.method()`

#### Test 2.2 — Loading state
- **Name**: `while_the_service_is_loading_then_shows_spinner()`
- **Type**: unit test with mock
- **Arrange**: service mock pending (not resolved)
- **Act**: initialize the component
- **Assert**: spinner visible, list not visible

#### Test 2.3 — Error state
- **Name**: `given_the_service_fails_then_shows_error_message()`
- **Type**: unit test with mock
- **Arrange**: service mock throws error
- **Act**: initialize the component
- **Assert**: error message visible, spinner not visible

---

## Integration tests between components
(Only if there is communication between components within the same feature)

#### Test I.1
- **Name**: `when_..._then_...()`
- **Type**: integration
- **Components involved**: ComponentA + ComponentB
- **Arrange**: ...
- **Act**: ...
- **Assert**: ...

---

## Second-priority tests
Tests that are important but not blocking for the first delivery:
- `test_name` — reason

## Excluded tests and reason

| Candidate test | Reason for exclusion |
|---|---|
| Verify button color | Visual detail, not behavior |
| ... | ... |

---

## Next step
Continue with `/why` to document the reason for each change before committing.
```

### Step 7 — Persist the plan

1. Name the file: `docs/specs/<feature-kebab-case>.tdd-plan-ui.md`
2. Write the complete plan
3. Confirm the file path with the user

### Step 8 — Verbal summary to the user

Communicate in text (not in the file):
- How many Smart and Dumb components the feature has
- The first test to start with
- Whether there is any visual state that is especially complex to test
- Reminder to continue with `/why`

---

## Plan rules

- **Test behavior, not implementation** — the test doesn't know whether there's a `div` or a `span`, it knows whether the text appears
- **One visual state = at least one test** — every ✅ in the states table has its test
- **Mocks are for services, not for child components** — if you mock a child component, you are not testing the integration
- **If a Dumb component needs more than 5 lines of Arrange**, the component has too many responsibilities
- **Don't test the framework** — don't verify that Angular/React renders, verify that YOUR component behaves as expected

---

## What this skill does NOT do

- Does not write the test code — only the plan
- Does not write the component implementation
- Does not cover business logic — that must live in services or in the backend
- Does not guarantee visual coverage (that's what visual testing / snapshot testing is for)
- Does not run `/why` — only references it

---

## Example usage

```
/tdd-plan-ui
/tdd-plan-ui docs/specs/reset-password.spec.md
/tdd-plan-ui I want the test plan for the registration form
```
