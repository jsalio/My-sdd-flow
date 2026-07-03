---
name: solution-structure
description: >
  Structure a backend solution using Jorge's physical project/package
  organization pattern: a Core with contracts, independent Boundary packages
  per technology, and API projects as the assembly point. Use this skill
  whenever the user asks to organize a solution, structure a project, decide
  how to split packages or projects, set up a new backend application, or
  asks where something should live in the codebase. Triggers on: "how should
  I structure my solution", "where does this belong", "set up a new project",
  "organize my packages", "clean architecture project structure",
  "hexagonal architecture folders", "Boundaries pattern", or any request
  to decide the physical layout of a backend application. Always use together
  with domain-layer-design and contract-composition skills when building a
  complete backend feature. Apply this skill even when the user does not
  mention structure explicitly — if they are starting a new feature or
  application, the structure is part of the work.
---

# Solution Structure — Jorge's Pattern

## What this skill does

Produces the physical project/package organization for any backend
application in any language. The structure makes the dependency direction
a compiler constraint, not a convention. The Core never knows how anything
is implemented. Boundaries are independently replaceable. APIs are the
only assembly point.

Read the three rules first. Then read the structure model. Then read the
language mapping for the target language. Then produce the layout.

---

## Relationship with other skills

This skill defines **where code lives physically**.
`contract-composition` defines **what the contracts look like**.
`domain-layer-design` defines **how use cases consume those contracts**.

A complete backend application requires all three:
1. `solution-structure` → physical layout, dependency direction
2. `contract-composition` → boundary contracts between layers
3. `domain-layer-design` → use cases inside Core

---

## The Three Rules

### 1. Core is the highest point in the dependency hierarchy

Core references nothing outside itself. No frameworks, no ORMs, no HTTP
libraries, no serialization packages. It contains only:

- Domain models
- Domain primitives
- Use cases
- Contract definitions (interfaces / traits / protocols)
- Domain errors

Everything else references Core. Core references nothing.

This is not a convention enforced by discipline. It is a physical constraint
enforced by the project/package system. If Core has no dependency on
`Boundaries.Json`, it is structurally impossible for a Newtonsoft type to
appear in Core.

### 2. One Boundary per technology responsibility

Each external technology gets its own independent project/package named
`Boundaries.<Technology>`. It contains exactly one thing: the implementation
of the contracts that technology satisfies.

```
Boundaries.Json         ← implements IJsonSerializer
Boundaries.SqlServer    ← implements IBatchRepository, IWorkflowRepository
Boundaries.AzureStorage ← implements IPageStoragePort
Boundaries.Cache        ← implements IAppCache
Boundaries.Email        ← implements IEmailPort
```

A Boundary knows Core. Core does not know the Boundary.
A Boundary never exposes its technology types upward.
Swapping a technology means replacing one Boundary project. Nothing else changes.

### 3. APIs are the only assembly point

API projects (HTTP APIs, workers, CLI tools, etc.) are the outermost layer.
They are the only place where:

- Boundaries are referenced
- Contracts are wired to implementations (dependency injection)
- The application is composed from its parts

An API project says: "for `IJsonSerializer` use `Boundaries.Json`". That
decision lives in one place and affects nothing in Core or Boundaries.

Multiple APIs can share the same Boundaries. If three APIs need the same
JSON configuration, they all install `Boundaries.Json`. The decision of
which library to use was made once, lives in one place, and is consistent
everywhere.

---

## The Dependency Direction

```
                    ┌─────────────────────────────┐
                    │           Core              │
                    │                             │
                    │  Domain models              │
                    │  Domain primitives          │
                    │  Use cases                  │
                    │  Contract definitions       │
                    │  Domain errors              │
                    │                             │
                    │  references: nothing        │
                    └──────────────┬──────────────┘
                                   │ all Boundaries
                                   │ reference Core
          ┌────────────────────────┼───────────────────────┐
          │                        │                       │
┌─────────▼────────┐   ┌──────────▼───────┐   ┌──────────▼────────┐
│ Boundaries.Json  │   │ Boundaries.Sql   │   │ Boundaries.Azure  │
│                  │   │                  │   │                   │
│ refs: Core       │   │ refs: Core       │   │ refs: Core        │
│ refs: Newtonsoft │   │ refs: EF Core    │   │ refs: Azure SDK   │
└─────────┬────────┘   └──────────┬───────┘   └──────────┬────────┘
          │                        │                       │
          └────────────────────────┼───────────────────────┘
                                   │ APIs reference
                                   │ the Boundaries they need
                    ┌──────────────▼──────────────┐
                    │         Api.Digitalization  │
                    │         Api.Router          │
                    │         Api.Indexer         │
                    │                             │
                    │  refs: Core                 │
                    │  refs: Boundaries.*         │
                    │  wires contracts to impls   │
                    └─────────────────────────────┘
```

The arrows always point inward. Nothing in this diagram ever reverses.

---

## Naming Conventions

### Core
Always named `Core` or `<AppName>.Core`. One project. Contains everything
the domain owns.

### Boundaries
Always named `Boundaries.<Technology>` where `<Technology>` is the
external system or library being encapsulated:

| Technology          | Project name              |
|---------------------|---------------------------|
| SQL Server + EF     | `Boundaries.SqlServer`    |
| PostgreSQL          | `Boundaries.PostgreSql`   |
| MongoDB             | `Boundaries.MongoDb`      |
| Redis               | `Boundaries.Redis`        |
| Azure Blob Storage  | `Boundaries.AzureStorage` |
| AWS S3              | `Boundaries.S3`           |
| JSON (Newtonsoft)   | `Boundaries.Json`         |
| Email (SendGrid)    | `Boundaries.SendGrid`     |
| File System         | `Boundaries.FileSystem`   |

The name screams what technology is encapsulated. No ambiguity.

### APIs
Named after what they do, not what they use:

| Purpose                      | Project name              |
|------------------------------|---------------------------|
| Digitalization HTTP API      | `Api.Digitalization`      |
| Router service               | `Api.Router`              |
| Background indexer           | `Api.Indexer`             |
| CLI tool                     | `Cli.Migration`           |

---

## What Goes Where

| Thing                        | Lives in              | Reason                                      |
|------------------------------|-----------------------|---------------------------------------------|
| Domain models                | Core                  | Domain owns its shape                       |
| Domain primitives            | Core                  | Domain owns its vocabulary                  |
| Use cases                    | Core                  | Business logic belongs to the domain        |
| Contract definitions         | Core                  | Domain dictates, infrastructure adapts      |
| Domain errors                | Core                  | Error types are part of the contract        |
| Repository implementations   | Boundaries.SqlServer  | Infrastructure detail                       |
| ORM configurations           | Boundaries.SqlServer  | Infrastructure detail                       |
| JSON serialization config    | Boundaries.Json       | Infrastructure detail                       |
| Cache implementations        | Boundaries.Cache      | Infrastructure detail                       |
| DI registration              | Api.*                 | Assembly point decision                     |
| HTTP controllers/handlers    | Api.*                 | Delivery mechanism                          |
| appsettings / config files   | Api.*                 | Environment-specific, belongs to the host   |

---

## The Boundary Contract

A Boundary is correctly implemented when:

1. It references Core — to know the contracts it must satisfy
2. It references its technology package — to implement those contracts
3. It exposes **nothing** from its technology package toward Core or APIs
4. Core compiles without any reference to this Boundary
5. Replacing this Boundary with a different implementation requires zero
   changes in Core

If any of these five points fails, the Boundary is leaking.

---

## Language Mapping

Read the section for the target language before producing the structure.

### C# / .NET

```
Solution.sln
├── Core/
│   ├── Core.csproj                  ← no external NuGet references
│   ├── Model/
│   │   ├── Batches/
│   │   ├── Documents/
│   │   └── DomainPrimitives/
│   ├── Ports/
│   │   └── Repositories/
│   │       ├── IBatchRepositoryPort.cs
│   │       └── IJsonSerializer.cs
│   └── UseCases/
│       └── Batches/
│           └── CreateBatch.cs
│
├── Boundaries.SqlServer/
│   ├── Boundaries.SqlServer.csproj  ← refs: Core, EF Core, SqlClient
│   ├── Repositories/
│   │   └── BatchRepository.cs       ← implements IBatchRepositoryPort
│   └── Context/
│       └── AppDbContext.cs
│
├── Boundaries.Json/
│   ├── Boundaries.Json.csproj       ← refs: Core, Newtonsoft.Json
│   └── JsonSerializer.cs            ← implements IJsonSerializer
│
├── Boundaries.AzureStorage/
│   ├── Boundaries.AzureStorage.csproj ← refs: Core, Azure.Storage.Blobs
│   └── PageStorageAdapter.cs          ← implements IPageStoragePort
│
└── Api.Digitalization/
    ├── Api.Digitalization.csproj    ← refs: Core, all needed Boundaries
    ├── Program.cs                   ← wires contracts to implementations
    └── Controllers/
        └── BatchController.cs
```

DI registration in `Program.cs` (the assembly point):
```csharp
// This is the only place where Boundaries are wired to contracts
builder.Services.AddScoped<IBatchRepositoryPort, BatchRepository>();
builder.Services.AddScoped<IJsonSerializer, JsonSerializer>();
builder.Services.AddScoped<IPageStoragePort, PageStorageAdapter>();
```

### Go

```
myapp/
├── core/
│   ├── contracts/               ← interface definitions
│   │   ├── batch_repository.go
│   │   └── json_serializer.go
│   ├── usecases/
│   │   └── create_batch.go
│   └── model/
│       └── batch.go
│
├── boundaries/
│   ├── sqlserver/               ← implements contracts, refs sqlx/gorm
│   │   └── batch_repository.go
│   ├── json/                    ← implements contracts, refs encoding/json
│   │   └── json_serializer.go
│   └── azurestorage/            ← implements contracts, refs Azure SDK
│       └── page_storage.go
│
└── api/
    ├── digitalization/          ← wires everything together
    │   ├── main.go
    │   └── handlers/
    └── router/
        └── main.go
```

### Rust

```
workspace/
├── Cargo.toml                   ← workspace definition
│
├── core/
│   ├── Cargo.toml               ← no external dependencies
│   ├── src/
│   │   ├── contracts/
│   │   │   ├── batch_repository.rs
│   │   │   └── json_serializer.rs
│   │   ├── usecases/
│   │   │   └── create_batch.rs
│   │   └── model/
│   │       └── batch.rs
│
├── boundaries-sqlserver/
│   ├── Cargo.toml               ← deps: core, sqlx, tokio
│   └── src/
│       └── batch_repository.rs  ← implements BatchRepositoryPort
│
├── boundaries-json/
│   ├── Cargo.toml               ← deps: core, serde, serde_json
│   └── src/
│       └── json_serializer.rs   ← implements JsonSerializerPort
│
└── api-digitalization/
    ├── Cargo.toml               ← deps: core, boundaries-*, axum
    └── src/
        └── main.rs              ← wires everything, starts the server
```

---

## Checklist Before Returning Structure

Before presenting a structure to the user, verify:

- [ ] Core has zero references to any Boundary or external framework
- [ ] Each Boundary references only Core and its own technology package
- [ ] No technology types from a Boundary appear in Core contracts
- [ ] Each Boundary is named `Boundaries.<Technology>`
- [ ] API projects are the only place where contracts are wired to implementations
- [ ] Multiple APIs can share a Boundary without duplicating its logic
- [ ] Core compiles and its tests run without any Boundary being present

---

## See Also

- `contract-composition` — how to define the contracts that live in Core
- `domain-layer-design` — how to implement the use cases that live in Core
- `api-layer` — how to expose use cases over HTTP from the Api.* projects
- `references/structure-csharp.md` — extended C# solution example
- `references/structure-go.md` — extended Go module example
- `references/structure-rust.md` — extended Rust workspace example
