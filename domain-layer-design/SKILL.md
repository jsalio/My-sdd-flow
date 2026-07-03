---
name: domain-layer-design
description: >
  Apply Jorge's domain/business layer architecture pattern to any backend
  application in any programming language. Use this skill whenever the user
  asks to build a backend feature, use case, service, or business operation —
  regardless of language (C#, Go, Rust, Java, Python, TypeScript, etc.).
  Triggers on: "create a use case", "build a service", "implement business
  logic", "design a domain layer", "backend feature", "clean architecture",
  "hexagonal architecture", "ports and adapters", or any request to structure
  a backend operation. Always apply this skill even if the user does not
  explicitly mention architecture — if they want to build a backend feature,
  this is how to structure it.
---

# Domain Layer Design — Jorge's Pattern

## What this skill does

Produces backend business layer code in any language following five
language-agnostic principles. The output is always simple to navigate,
safe to change, and honest about what can go wrong.

Before writing any code, read the five principles below. Then read the
language mapping section to find the idiomatic translation for the target
language. Then produce the files.

---

## The Five Principles

### 1. One operation, one unit

Each business operation lives in its own isolated container (class, struct,
module — whatever the language calls it). Its name states exactly what it
does: `CreateBatch`, `FindUserById`, `PublishInvoice`.

Never mix multiple operations in a single container. A container with ten
methods is ten use cases pretending to be one.

### 2. Borders are contracts, not implementations

The business layer never speaks directly to infrastructure (database, HTTP
client, queue, file system). It defines the shape it needs — a contract /
interface / trait / protocol — and the outside world adapts to it.

Two kinds of contracts:

- **Input port** — how the outside world delivers data to the use case
  (e.g. `BuildRequest()` / `build_request()`).
- **Output port** — what the use case needs from infrastructure
  (e.g. `BatchRepositoryPort`, `WorkflowRepositoryPort`).

The domain owns the contract definitions. Infrastructure owns the
implementations.

### 3. The result is a value, not an event

A business operation returns a typed result that covers both success and
failure. Errors are not exceptional interruptions — they are expected
outcomes with type, kind, and useful information.

The result must distinguish at minimum two failure kinds:

- **Validation failure** — preconditions were not met (wrong input, missing
  data, business rule violated). The caller should respond with a 4xx or
  equivalent.
- **Execution failure** — the operation was valid but something went wrong
  at runtime (timeout, storage error, external service failure). The caller
  should respond with a 5xx or equivalent.

### 4. The incorrect path must not be representable

Validation is always internal and private. The caller cannot skip it, cannot
call it separately, and does not need to know it exists.

There is exactly one public entry point per use case: `Execute()` /
`execute()`. It validates internally before doing anything else. The caller
receives a result; they cannot trigger an invalid execution path.

### 5. Intent is visible without reading the implementation

The name of the use case, the contracts it receives, and the type it returns
tell the full story. A developer new to the codebase should understand what
a feature does by reading only the surface — the file name, the constructor
parameters, and the return type.

Document non-obvious behaviors and side effects. Do not document what the
name already says.

---

## Anatomy of a Use Case

Every use case has exactly these parts, in this order:

```
1. Documentation (public doc comment)
2. Dependencies (input port + output ports, injected via constructor)
3. Constructor (validates that dependencies are not null/nil)
4. Execute() — the single public method
   a. Build the request once from the input port
   b. Validate internally (private method)
   c. Return validation error if invalid
   d. Perform the operation
   e. Return success value or execution error
5. validate() — private method, never exposed
```

---

## Domain Types

The Core contains three categories of types beyond use cases. Each has its
own rules and lives in its own file.

### Enums

Enums describe a closed set of meaningful states, events, or options that
the domain owns. They live in the Core and never reference infrastructure.

**Location rules:**
- If the enum belongs to a specific model → same folder as that model
- If the enum is used across multiple models → `Core/Enum/` folder
- One enum per file, always

**Documentation rules:**
Document every value. The name of a value is not enough — the doc comment
explains what that value means in business terms, when it applies, and any
constraints or warnings the caller needs to know.

This is especially critical for:
- **Bitwise / Flags enums** — each bit position must explain what capability
  or permission it represents and how it combines with others
- **Status enums** — each state must explain what it means for the entity's
  lifecycle and what transitions are valid from it
- **Event enums** — each event must explain what business action it records

Example — status enum:
```csharp
/// <summary>
/// Represents the possible states of a batch throughout its lifecycle.
/// </summary>
public enum BatchStatus
{
    /// <summary>
    /// The batch has been created but no pages have been added yet.
    /// No processing can begin until at least one page exists.
    /// </summary>
    Created = 1,

    /// <summary>
    /// The batch is being actively processed by an operator.
    /// Only one operator can hold a batch in this state at a time.
    /// </summary>
    InProgress = 2,

    /// <summary>
    /// The batch is waiting for quality assurance review.
    /// Cannot be released until QA approves it.
    /// </summary>
    PendingQa = 3,

    /// <summary>
    /// The batch has been released. Its documents are available downstream.
    /// This state is terminal — a released batch cannot be modified.
    /// </summary>
    Released = 4
}
```

Example — bitwise / flags enum:
```csharp
/// <summary>
/// Represents the access permissions for a workflow.
/// Values are powers of two to support bitwise combination via [Flags].
/// </summary>
[Flags]
public enum WorkflowPermission
{
    /// <summary>No permissions assigned.</summary>
    None = 0,

    /// <summary>
    /// Allows reading batch content within this workflow.
    /// </summary>
    Read = 1,

    /// <summary>
    /// Allows creating new batches within this workflow.
    /// </summary>
    Create = 2,

    /// <summary>
    /// Allows releasing batches. Requires Read to be meaningful.
    /// </summary>
    Release = 4,

    /// <summary>
    /// Allows deleting batches. This operation is irreversible.
    /// </summary>
    Delete = 8,

    /// <summary>
    /// Full access: Read | Create | Release | Delete.
    /// </summary>
    All = Read | Create | Release | Delete
}
```

### Domain Primitives

Domain primitives wrap simple types (string, int, long) in a named type
that carries meaning and optionally enforces invariants.

```csharp
/// <summary>
/// Represents a batch's unique identifier.
/// Wraps long to prevent passing raw IDs where a BatchId is expected.
/// </summary>
public sealed class BatchId
{
    public long Value { get; }

    public BatchId(long value)
    {
        if (value <= 0)
            throw new ArgumentException("BatchId must be a positive value.");
        Value = value;
    }
}
```

Use domain primitives when a raw type would be accepted by the compiler
in a place where the wrong value would cause a silent bug.
`FindById(long batchId, long workflowId)` — the compiler accepts them
swapped. `FindById(BatchId batchId, WorkflowId workflowId)` — it does not.

### Domain Models

Domain models represent the entities and value objects the business operates
on. They live in `Core/Model/<Aggregate>/`.

Rules:
- No ORM annotations, no serialization attributes, no HTTP attributes
- No references to infrastructure types
- One file per model
- Document non-obvious properties and invariants

---

## Language Mapping

Read the section for the target language before writing code.

### C# (.NET)

| Concept            | C# translation                                      |
|--------------------|-----------------------------------------------------|
| Use case container | `public sealed class CreateBatch`                   |
| Input port         | `interface ICreateBatchPort { BuildRequest(); }`    |
| Output port        | `interface IBatchRepositoryPort { ... }`            |
| Result type        | `Option<T, CreateBatchError>` (Optional library) or `(T result, CreateBatchError error)` tuple |
| Error type         | `sealed class CreateBatchError` with `ErrorKind` enum |
| Validation         | `private IEnumerable<string> Validate(request)` — never public |
| Documentation      | XML doc comments (`/// <summary>`) on all public members |
| Visibility         | `private` enforces the internal validation rule    |

**Key rule for C#**: never return `Exception` as the error type. Always define
a domain-specific error class with a `Kind` discriminator so callers can
react differently to validation vs execution failures.

### Go

| Concept            | Go translation                                       |
|--------------------|------------------------------------------------------|
| Use case container | `type CreateBatch struct { ... }`                    |
| Input port         | `type CreateBatchPort interface { BuildRequest() }` |
| Output port        | `type BatchRepositoryPort interface { ... }`         |
| Result type        | `(BatchCreateResponse, *CreateBatchError)` — idiomatic multiple return |
| Error type         | `type CreateBatchError struct { Kind ErrorKind; Messages []string; Cause error }` |
| Validation         | `func (uc *CreateBatch) validate(req) []string` — lowercase = package-private |
| Documentation      | Go doc comments (`// CreateBatch ...`) on exported types and functions |
| Visibility         | Lowercase first letter = unexported — enforces private validation |
| Constructor        | `func NewCreateBatch(...) (*CreateBatch, error)` — returns error if deps are nil |

**Key rule for Go**: do not use `error` as the return type for the use case.
Define `*CreateBatchError` so the caller can switch on `Kind` without type
assertions.

### Rust

| Concept            | Rust translation                                     |
|--------------------|------------------------------------------------------|
| Use case container | `pub struct CreateBatch<P, B, W> where ...`          |
| Input port         | `pub trait CreateBatchPort { fn build_request(&self) -> CreateBatchRequest; }` |
| Output port        | `pub trait BatchRepositoryPort { ... }`              |
| Result type        | `Result<BatchCreateResponse, CreateBatchError>`      |
| Error type         | `pub enum CreateBatchError { Validation(Vec<String>), Execution(RepositoryError) }` |
| Validation         | `fn validate(&self, req: &CreateBatchRequest) -> Vec<String>` — no `pub` |
| Documentation      | `///` doc comments on all `pub` items               |
| Visibility         | No `pub` on `validate` — enforces private validation |
| Constructor        | `pub fn new(port: P, batch_repo: B, workflow_repo: W) -> Self` |
| Error propagation  | Use `?` with `.map_err(CreateBatchError::Execution)` to keep the happy path clean |

**Key rule for Rust**: the `enum` error type gives exhaustive match for free.
The compiler rejects any caller that doesn't handle both `Validation` and
`Execution` variants. This makes principle 4 a compiler guarantee, not a
convention.

### Python

| Concept            | Python translation                                   |
|--------------------|------------------------------------------------------|
| Use case container | `class CreateBatch:` with `__init__` for dependencies |
| Input port         | `class CreateBatchPort(Protocol): def build_request(self) -> CreateBatchRequest` |
| Output port        | `class BatchRepositoryPort(Protocol): ...`           |
| Result type        | `tuple[BatchCreateResponse, None] \| tuple[None, CreateBatchError]` or a `Result` dataclass |
| Error type         | `@dataclass class CreateBatchError:` with `ErrorKind` enum |
| Validation         | `def __validate(self, req) -> list[str]` — name-mangled, effectively private |
| Documentation      | Docstrings on class and `execute` method             |
| Visibility         | Double underscore prefix `__validate` enforces private validation |
| Type hints         | Always use full type hints — they are the contract   |

### TypeScript / Node.js

| Concept            | TypeScript translation                               |
|--------------------|------------------------------------------------------|
| Use case container | `export class CreateBatch { constructor(...) {} }`   |
| Input port         | `interface CreateBatchPort { buildRequest(): CreateBatchRequest }` |
| Output port        | `interface BatchRepositoryPort { ... }`              |
| Result type        | `{ ok: true; value: BatchCreateResponse } \| { ok: false; error: CreateBatchError }` discriminated union |
| Error type         | `type CreateBatchError = { kind: 'validation'; messages: string[] } \| { kind: 'execution'; cause: Error }` |
| Validation         | `private validate(req: CreateBatchRequest): string[]` |
| Documentation      | JSDoc on the class and `execute` method              |
| Visibility         | `private` keyword on `validate`                      |

### Java / Kotlin

| Concept            | Java/Kotlin translation                              |
|--------------------|------------------------------------------------------|
| Use case container | `public final class CreateBatch` / `class CreateBatch` |
| Input port         | `interface CreateBatchPort { CreateBatchRequest buildRequest(); }` |
| Output port        | `interface BatchRepositoryPort { ... }`              |
| Result type        | `Either<CreateBatchError, BatchCreateResponse>` (Vavr/Arrow) or a sealed `Result` class |
| Error type         | `sealed class CreateBatchError` with subclasses for Validation and Execution |
| Validation         | `private List<String> validate(CreateBatchRequest req)` |
| Documentation      | Javadoc / KDoc on class and `execute`                |

---

## Output Structure

When generating code for a use case, always produce these files:

```
contracts/
  create_batch_port.(ext)        ← input port / interface
  batch_repository_port.(ext)    ← output port / interface
usecases/
  create_batch_error.(ext)       ← domain error type
  create_batch.(ext)             ← the use case itself
```

Optionally, if the user wants to see end-to-end:
```
adapters/http/
  batch_handler.(ext)            ← shows how a caller uses the use case
```

---

## Documentation Rules

Document the **why** and **side effects**. Let the name explain the **what**.

Always document:
- Non-obvious behaviors (e.g. "if auto_name contains %BatchNumber%, the name
  is updated after creation as a side effect")
- What the error kinds mean for the caller
- Constructor parameters

Never document:
- What the method name already states
- Implementation details that belong in inline comments

---

## Checklist Before Returning Code

Before presenting code to the user, verify:

- [ ] `validate()` is private — not callable from outside
- [ ] `execute()` is the only public method on the use case
- [ ] `BuildRequest()` / `build_request()` is called exactly once
- [ ] The error type has at least two distinct kinds (Validation, Execution)
- [ ] The error type is domain-specific, not a generic exception/error
- [ ] Constructor fails fast if any dependency is null/nil
- [ ] No infrastructure types leak into the use case (no DB clients, no HTTP types)
- [ ] The use case name is a verb phrase describing the business operation
- [ ] Documentation covers non-obvious behavior and side effects
- [ ] Every enum value has a doc comment explaining its business meaning
- [ ] Bitwise enums use explicit powers of two and document combinations
- [ ] Enums that belong to one model live next to that model
- [ ] Enums shared across models live in `Core/Enum/`
- [ ] Domain primitives wrap raw types that could be silently misused
- [ ] Domain models have no ORM, HTTP, or serialization annotations

---

## Quick Reference: What Goes Where

| Thing                          | Location                    | Reason                                        |
|--------------------------------|-----------------------------|-----------------------------------------------|
| Business rules                 | Use case                    | Domain owns the rules                         |
| Validation logic               | Use case (private)          | Must be non-bypassable                        |
| Contract / interface definitions | `Core/Ports/`             | Domain dictates, infrastructure adapts        |
| Enum for one model             | `Core/Model/<Aggregate>/`   | Belongs to that model's vocabulary            |
| Enum shared across models      | `Core/Enum/`                | Transversal domain vocabulary                 |
| Domain primitives              | `Core/Model/DomainPrimitives/` | Wrap raw types, enforce invariants         |
| Domain models                  | `Core/Model/<Aggregate>/`   | One file per model                            |
| Domain errors                  | `Core/UseCases/<Feature>/`  | Each use case owns its error type             |
| DB queries / ORM               | `Boundaries.SqlServer/`     | Infrastructure detail                         |
| HTTP parsing                   | `Api.*/`                    | Delivery mechanism detail                     |
| DI registration                | `Api.*/`                    | Assembly point, outermost layer               |
| Logging                        | Caller / adapter            | Use case stays pure                           |

---

## See Also

For language-specific deep dives, see:
- `references/patterns-csharp.md` — C# Option type and sealed error classes
- `references/patterns-go.md` — Go multi-return and unexported validation
- `references/patterns-rust.md` — Rust enum errors and the `?` operator

For how to define and compose the contracts this skill consumes, see:
- `contract-composition` skill — atomic capabilities, use case contracts,
  one implementation satisfying many contracts

For where everything lives physically in the solution, see:
- `solution-structure` skill — Core, Boundaries, APIs and dependency direction
