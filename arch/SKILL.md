---
name: arch
description: "Architecture skill. Detects the architectural pattern of an existing project from README and code, or defines Clean Architecture / Hexagonal from scratch for new projects. Maps the feature from /sdd to the correct layers and structure. Language and framework agnostic."
trigger: /arch
---

# /arch — Feature Architecture

Detects or defines the project's architecture and maps the feature to the right place within it.

This skill is the **third step of the pipeline**:
```
/sdd → /impact → [/arch] → /tdd-plan → /why
```

---

## When to use this skill

- After completing `/impact`
- When you're starting a new project and need to define the structure
- When you arrive at an existing project and need to understand its pattern before adding code
- When you're not sure which layer or module the new code should live in

---

## What it produces

A file `docs/specs/<feature-name>.arch.md` with:
- Detected or defined architectural pattern
- Folder/module structure for the feature
- Mapping of each spec element to its corresponding layer
- Contracts between layers (interfaces, ports)
- Architectural decisions with their explicit reason
- What must NOT cross layers

---

## Steps to follow (in order)

### Step 1 — Determine the operating mode

There are two modes. Choose the correct one before continuing:

**Mode A — Existing project (most common)**
→ Detect the architectural pattern by reading the README and code
→ Adapt the feature to the existing pattern

**Mode B — New project**
→ Define Clean Architecture / Hexagonal from scratch
→ Propose a complete folder structure

To determine the mode: check whether source code exists in the project.
- If there is code → Mode A
- If there is no code or the project is empty → Mode B

### Step 2A — Detection (existing project)

#### Step 2A.1 — Read the README
Look for explicit mentions of:
- Architectural pattern (Clean Architecture, Hexagonal, MVC, CQRS, etc.)
- Documented folder structure
- Project conventions
- Prior design decisions

#### Step 2A.2 — Read the code if the README is not enough
Inspect in this order:
1. Root folder structure of the project
2. An existing domain entity (to see how they model things)
3. An existing use case or service (to see how they orchestrate)
4. An existing repository or adapter (to see how they separate infrastructure)
5. An existing controller or endpoint (to see how they expose functionality)

If after steps 1-5 the pattern is still not clear,
read one more file from the project that the user considers representative
and ask: "Is this file a typical example of how the project is organized?"


#### Step 2A.3 — Classify the detected pattern

| Pattern | Key signals |
|---|---|
| **Clean Architecture** | Layers: Domain, Application, Infrastructure, Presentation. Dependencies point inward. |
| **Hexagonal (Ports & Adapters)** | Ports (interfaces) in the core, adapters on the outside. |
| **MVC** | Models, Views, Controllers. Business logic frequently mixed with controllers. |
| **CQRS** | Explicit separation of Commands and Queries. |
| **Layered / N-tier** | Horizontal layers: presentation, business, data. |
| **No clear pattern** | Mixed code, without consistent separation of concerns. |

If the pattern is not Clean Architecture or Hexagonal, document it as-is **and propose how to incorporate the feature following the existing pattern**, without forcing a complete refactor.

### Step 2B — Definition (new project)

Define Clean Architecture with this base structure, adapted to the project's language:

```
src/
├── domain/              # Core — no external dependencies
│   ├── entities/        # Entities and value objects
│   ├── repositories/    # Interfaces (outbound ports)
│   └── services/        # Pure domain logic
│
├── application/         # Use cases — orchestrates the domain
│   ├── use-cases/       # One file per use case
│   ├── dtos/            # Data transfer objects
│   └── ports/           # Inbound interfaces (inbound ports)
│
├── infrastructure/      # Concrete implementations
│   ├── persistence/     # Repository implementations
│   ├── external/        # Integrations with external services
│   └── config/          # Configuration and dependency injection
│
└── presentation/        # Exposure to the outside world
    ├── controllers/     # HTTP, GraphQL, CLI, etc.
    ├── middleware/      # Authentication, validation, logging
    └── mappers/         # Domain ↔ DTO transformation
```

**Dependency rule:**
```
presentation → application → domain
infrastructure → domain (implements its interfaces)
```
Never the other way around. The domain knows nothing outside of itself.

### Step 3 — Map the feature to the architecture

With the pattern clear (detected or defined), map each element of the `/sdd` spec to its place:

For each spec element, answer:
- Which layer does it live in?
- What is the file/class/module called?
- What interface or contract does it define?
- What does it depend on?

### Step 4 — Define contracts between layers

For each boundary between layers that the feature crosses, define:
- The **port** (interface) that the inner layer exposes
- The **adapter** (implementation) that the outer layer provides
- The **types** that cross the boundary (DTOs, commands, events)

Rule: **data that crosses layers must be simple types or DTOs, never domain entities.**

### Step 5 — Detect architecture violations

Review the proposed design against these rules:

| Violation | Signal |
|---|---|
| Inverted dependency | The domain layer imports something from infrastructure |
| Business logic in controller | The controller makes business decisions |
| Domain entity exposed in API | The response returns the entity directly, without a DTO |
| Repository with business logic | The repository does more than persist/retrieve data |
| Use case with direct DB access | The use case bypasses the repository |

If a violation is detected in the proposed design, flag it and fix it before continuing.

### Step 6 — Write the architecture document

```markdown
# Architecture Decision: <Feature Name>

**Feature**: <one-line description>
**Source spec**: docs/specs/<feature>.spec.md
**Date**: <current date>
**Mode**: Detection / New definition
**Architectural pattern**: <pattern name>

---

## Detected / defined pattern

### Description
<Explanation of the pattern in the context of this project>

### Layer structure
<ASCII diagram or description of the structure>

### Dependency rule
<How dependencies flow in this project>

---

## Feature mapping to the architecture

| Spec element | Layer | File / Module | Responsibility |
|---|---|---|---|
| Entity X | domain | domain/entities/X | Model + invariants |
| Use case Y | application | application/use-cases/Y | Orchestration |
| Repository Z | domain/infra | domain/repositories/IZ + infrastructure/persistence/Z | Port + adapter |
| Endpoint W | presentation | presentation/controllers/W | HTTP exposure |

---

## Contracts between layers

### Port: <PortName>
```
// Interface defining what the inner layer needs
// without knowing how it is implemented
interface PortName {
  method(params: Type): ReturnType
}
```
**Lives in**: domain/ or application/
**Implemented by**: infrastructure/

### DTO: <DTOName>
```
// Data that crosses the boundary between layers
// With no business logic
```
**Flow**: presentation → application (input) / application → presentation (output)

---

## Architectural decisions

| # | Decision | Reason | Rejected alternative |
|---|---|---|---|
| 1 | ... | ... | ... |

---

## Violations detected and corrected
(empty if there are none)

| Violation | Where it was | Correction applied |
|---|---|---|

---

## What must NOT cross layers
- Domain entities do not leave the domain layer
- Business logic does not live in controllers or repositories
- Infrastructure details (ORM, HTTP client) do not enter the domain
- <feature-specific constraints>

---

## Next step
Continue with `/tdd-plan` to define the Red/Green/Refactor test plan.
```
**Note**: Fill in only when there was a real alternative that was evaluated.

### Step 7 — Persist the document

1. Name the file: `docs/specs/<feature-kebab-case>.arch.md`
2. Write the complete document
3. Confirm to the user with the file path

### Step 8 — Verbal summary to the user

Communicate in text (not in a file):
- The detected pattern and whether the project applies it consistently
- The 2-3 most important architectural decisions for the feature
- Whether a violation was detected and how it was corrected
- Reminder to continue with `/tdd-plan`

---

## Analysis rules

- **Do not force a global refactor** — if the project has an established pattern even if it's not ideal, respect that pattern for the new feature. Document the technical debt if it exists.
- **Every decision needs a reason** — no architectural decision in the document is left without the "Reason" column
- **Contracts matter more than files** — define the interfaces first, the files after
- **If the pattern is inconsistent**, choose the most recent or best-structured part of the code as reference, not the worst

---

## What this skill does NOT do

- Does not generate implementation code
- Does not refactor the existing project
- Does not modify project files
- Does not decide the technology stack (that already comes from the project)
- Does not run `/tdd-plan` — only references it

---

## Example usage

```
/arch
/arch docs/specs/reset-password.spec.md
/arch I want to understand how this project is structured before adding notifications
```
