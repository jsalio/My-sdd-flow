---
name: contract-composition
description: >
  Define and compose minimal contracts (interfaces, traits, protocols) for
  backend domain layers in any programming language. Use this skill whenever
  the user asks to define interfaces, ports, contracts, or repository
  abstractions — regardless of language (C#, Go, Rust, Java, Python,
  TypeScript, etc.). Triggers on: "define an interface", "create a port",
  "design contracts", "repository interface", "what should my interface
  contain", "ports and adapters contracts", or any request to define the
  boundary between domain and infrastructure. Always use together with
  domain-layer-design skill when building a complete backend feature.
  Apply this skill even when the user does not mention contracts explicitly —
  if they are designing a use case, the contracts are part of the work.
---

# Contract Composition — Jorge's Pattern

## What this skill does

Produces minimal, composable contracts for any backend domain layer in any
language. The contracts are always honest about what each use case needs,
reusable across operations, and free of infrastructure knowledge.

Read the three principles first. Then read the composition model. Then read
the language mapping for the target language. Then produce the files.

---

## Relationship with domain-layer-design

This skill defines **what the use case depends on**.
`domain-layer-design` defines **how the use case uses those dependencies**.

They always work together. A complete backend feature requires both:
1. `contract-composition` → defines the boundary contracts
2. `domain-layer-design` → defines the use case that consumes them

---

## The Three Principles

### 1. Atomic capabilities — defined once

A capability is the smallest meaningful operation a use case can ask of
infrastructure. It has one responsibility and one name.

```
FindById        — retrieve one entity by its identifier
Persist         — store a new entity
UpdateName      — change the name of an existing entity
LogAction       — record an action that occurred
Exists          — check whether an entity matching a condition exists
```

Each capability is defined exactly once. It is never duplicated across
contracts. If two use cases need `FindById`, they both reference the same
definition.

### 2. Use case contracts — composed from capabilities

A use case contract declares exactly the capabilities that use case needs.
Nothing more. Nothing less.

```
CreateBatch needs:   Persist + UpdateName + LogAction
FindBatchById needs: FindById
GetBatchById needs:  FindById + GetVolumePath
ReleaseBatch needs:  FindById + UpdateStatus + LogAction
```

This makes the constructor of every use case self-documenting. Reading the
parameter types tells the full story of what the operation depends on.

### 3. One implementation — satisfies many contracts

The concrete repository class implements all the atomic capabilities.
It is still one class, one file, one place to maintain. The contracts are
small and focused. The implementation is complete.

```
BatchRepository implements:
    FindById + Persist + UpdateName + UpdateStatus +
    LogAction + GetVolumePath + Exists + ...
```

No duplication of logic. Contracts are the vocabulary. The implementation
is the dictionary.

---

## The Composition Model

```
Atomic capabilities          Use case contracts         Implementation
────────────────────         ──────────────────         ──────────────
IFindById           ─┐
IPersist            ─┼──→  ICreateBatchRepo    ─┐
ILogAction          ─┘                           │
                                                 ├──→  BatchRepository
IFindById           ─┐                           │     (one class,
IUpdateStatus       ─┼──→  IReleaseBatchRepo  ─┤      all methods)
ILogAction          ─┘                           │
                                                 │
IFindById           ────→  IFindBatchByIdRepo ─┘
```

The same atomic capability appears in multiple use case contracts without
being redefined. The implementation satisfies everything.

---

## Naming Conventions

### Atomic capabilities
Name them after **what they do**, not what entity they touch:

| Good                  | Avoid                        |
|-----------------------|------------------------------|
| `IFindById`           | `IBatchFinder`               |
| `IPersist`            | `IBatchSaver`                |
| `ILogAction`          | `IBatchLogger`               |
| `IExists`             | `IBatchExistenceChecker`     |
| `IUpdateStatus`       | `IBatchStatusUpdater`        |

Generic names allow reuse across aggregates when the signature matches.
Entity-specific names force duplication.

### Use case contracts
Name them after **the use case that owns them**:

| Use case        | Contract                  |
|-----------------|---------------------------|
| `CreateBatch`   | `ICreateBatchRepository`  |
| `FindBatchById` | `IFindBatchByIdRepository`|
| `ReleaseBatch`  | `IReleaseBatchRepository` |

The symmetry between use case name and contract name is intentional.
It makes navigation trivial.

---

## File Structure

```
contracts/
  capabilities/
    i_find_by_id.(ext)          ← atomic, reusable
    i_persist.(ext)             ← atomic, reusable
    i_log_action.(ext)          ← atomic, reusable
    i_exists.(ext)              ← atomic, reusable
    i_update_status.(ext)       ← atomic, reusable
  repositories/
    i_create_batch_repository.(ext)    ← composed, use-case-specific
    i_find_batch_by_id_repository.(ext)
    i_release_batch_repository.(ext)
```

---

## Language Mapping

Read the section for the target language before writing contracts.

### C# — interface inheritance

Atomic capability:
```csharp
/// <summary>
/// Retrieves a single entity by its identifier.
/// </summary>
public interface IFindById<T>
{
    T FindById(long id);
}
```

Use case contract composed from capabilities:
```csharp
/// <summary>
/// Storage operations required exclusively by CreateBatch.
/// </summary>
public interface ICreateBatchRepository
    : IPersist<BatchCreateRequest, BatchCreateResponse>,
      IUpdateBatchName,
      ILogAction
{ }
```

Implementation satisfies all contracts:
```csharp
public class BatchRepository
    : ICreateBatchRepository,
      IFindBatchByIdRepository,
      IReleaseBatchRepository
{
    public BatchCreateResponse Persist(BatchCreateRequest req) { ... }
    public BasicOperationResponse<BatchCreateResponse> UpdateBatchName(long id) { ... }
    public BatchActionLog LogAction(BatchActionLog log) { ... }
    public Batch FindById(long id) { ... }
    // ... rest of methods
}
```

### Go — interface embedding

Atomic capability:
```go
// FindByID retrieves a single entity by its identifier.
type FindByID interface {
    FindByID(id int64) (Batch, error)
}

type Persist interface {
    Persist(req CreateBatchRequest) (BatchCreateResponse, error)
}

type LogAction interface {
    LogAction(log BatchActionLog) error
}
```

Use case contract via embedding:
```go
// CreateBatchRepository declares exactly what CreateBatch needs.
// Nothing more.
type CreateBatchRepository interface {
    Persist       // embedded — defined once, reused here
    UpdateBatchName
    LogAction     // embedded — defined once, reused here
}
```

Implementation:
```go
// BatchRepository satisfies all repository contracts.
// One struct, all methods.
type BatchRepository struct { db *sql.DB }

func (r *BatchRepository) Persist(req CreateBatchRequest) (BatchCreateResponse, error) { ... }
func (r *BatchRepository) FindByID(id int64) (Batch, error) { ... }
func (r *BatchRepository) LogAction(log BatchActionLog) error { ... }
// Go's implicit interfaces: BatchRepository satisfies any interface
// whose methods it implements — no explicit declaration needed.
```

### Rust — trait bounds composition

Atomic capability:
```rust
pub trait FindById {
    fn find_by_id(&self, id: i64) -> Result<Batch, RepositoryError>;
}

pub trait Persist {
    fn persist(&self, req: CreateBatchRequest) -> Result<BatchCreateResponse, RepositoryError>;
}

pub trait LogAction {
    fn log_action(&self, log: BatchActionLog) -> Result<(), RepositoryError>;
}
```

Use case contract via trait bounds (no separate interface needed):
```rust
// The use case itself declares what it needs via trait bounds.
// This IS the contract — explicit, compiler-verified, zero overhead.
pub struct CreateBatch<R>
where
    R: Persist + UpdateBatchName + LogAction,
{
    repo: R,
}
```

Or as a composed trait when you want a named contract:
```rust
/// Storage contract for CreateBatch.
/// Composed from atomic capabilities.
pub trait CreateBatchRepository: Persist + UpdateBatchName + LogAction {}

// Blanket impl: any type satisfying all three traits automatically
// satisfies CreateBatchRepository.
impl<T> CreateBatchRepository for T
where
    T: Persist + UpdateBatchName + LogAction,
{}
```

### TypeScript — intersection types

Atomic capability:
```typescript
interface FindById<T> {
    findById(id: number): Promise<T>;
}

interface Persist<TReq, TRes> {
    persist(req: TReq): Promise<TRes>;
}

interface LogAction {
    logAction(log: BatchActionLog): Promise<void>;
}
```

Use case contract via intersection:
```typescript
// Intersection type IS the composition.
// No class hierarchy needed.
type CreateBatchRepository =
    Persist<CreateBatchRequest, BatchCreateResponse> &
    UpdateBatchName &
    LogAction;
```

### Python — Protocol composition

```python
from typing import Protocol, runtime_checkable

@runtime_checkable
class FindById(Protocol):
    def find_by_id(self, id: int) -> Batch: ...

@runtime_checkable
class Persist(Protocol):
    def persist(self, req: CreateBatchRequest) -> BatchCreateResponse: ...

# Composed protocol for the use case
class CreateBatchRepository(Persist, LogAction, Protocol):
    """Storage contract for CreateBatch. Nothing more."""
    ...
```

---

## Checklist Before Returning Contracts

Before presenting contracts to the user, verify:

- [ ] Every atomic capability has exactly one responsibility
- [ ] No atomic capability is defined more than once
- [ ] Every use case contract contains only what that use case needs
- [ ] No infrastructure types appear in any contract (no DB clients, ORMs, HTTP types)
- [ ] The implementation class satisfies all contracts without duplicating logic
- [ ] Contract names are symmetric with their use case names
- [ ] Atomic capabilities are in `capabilities/`, use case contracts in `repositories/`

---

## Common Mistakes

**Mistake: one giant interface per aggregate**
```csharp
// Avoid — 30 methods, every use case gets everything
public interface IBatchRepositoryPort { ... 30 methods ... }
```
Every use case receives capabilities it doesn't need. Testing requires
mocking 30 methods to test 3. Changes ripple unpredictably.

**Mistake: one interface per use case with duplicated methods**
```csharp
// Avoid — FindById defined three times
public interface ICreateBatchRepository { Batch FindById(long id); ... }
public interface IReleaseBatchRepository { Batch FindById(long id); ... }
public interface IGetBatchRepository { Batch FindById(long id); ... }
```
Logic is duplicated. Three places to update when the signature changes.

**Correct: atomic capabilities composed per use case**
```csharp
// FindById defined once, composed into three contracts
public interface ICreateBatchRepository : IFindById<Batch>, IPersist, ILogAction { }
public interface IReleaseBatchRepository : IFindById<Batch>, IUpdateStatus, ILogAction { }
public interface IGetBatchRepository : IFindById<Batch>, IGetVolumePath { }
```

---

## See Also

- `domain-layer-design` — how use cases consume these contracts
- `solution-structure` — where contracts and implementations live physically
- `references/composition-csharp.md` — extended C# examples with generics
- `references/composition-go.md` — extended Go examples with embedding
- `references/composition-rust.md` — extended Rust examples with blanket impls
