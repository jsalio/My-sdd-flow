# C# — Extended Solution Example

## Solution layout

```
Solution.sln
├── Core/
│   ├── Core.csproj
│   ├── Model/
│   │   ├── Batches/
│   │   │   └── Batch.cs
│   │   ├── Workflows/
│   │   │   └── Workflow.cs
│   │   └── DomainPrimitives/
│   │       └── BatchId.cs
│   ├── Ports/
│   │   └── Repositories/
│   │       ├── IBatchRepositoryPort.cs
│   │       ├── IWorkflowRepositoryPort.cs
│   │       └── IJsonSerializer.cs
│   └── UseCases/
│       └── Batches/
│           ├── CreateBatch.cs
│           └── CreateBatchError.cs
│
├── Boundaries.SqlServer/
│   ├── Boundaries.SqlServer.csproj
│   ├── Repositories/
│   │   ├── BatchRepository.cs
│   │   └── WorkflowRepository.cs
│   └── Context/
│       └── AppDbContext.cs
│
├── Boundaries.Json/
│   ├── Boundaries.Json.csproj
│   └── JsonSerializer.cs
│
├── Boundaries.AzureStorage/
│   ├── Boundaries.AzureStorage.csproj
│   └── PageStorageAdapter.cs
│
├── Api.Digitalization/
│   ├── Api.Digitalization.csproj
│   ├── Program.cs
│   └── Controllers/
│       └── BatchController.cs
│
├── Api.Integration/
│   ├── Api.Integration.csproj
│   ├── Program.cs
│   └── Controllers/
│       └── BatchIntegrationController.cs
│
└── Core.Tests/
    ├── Core.Tests.csproj
    └── UseCases/
        └── CreateBatchTests.cs
```

## Core.csproj — no external references

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
    <Nullable>enable</Nullable>
    <GenerateDocumentationFile>true</GenerateDocumentationFile>
  </PropertyGroup>

  <!--
    No <PackageReference> and no <ProjectReference> to anything outside
    this project. If a NuGet package appears here, Core has started
    leaking an infrastructure dependency.
  -->

</Project>
```

## Boundaries.SqlServer.csproj — references Core and its own technology

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
    <Nullable>enable</Nullable>
  </PropertyGroup>

  <ItemGroup>
    <ProjectReference Include="..\Core\Core.csproj" />
  </ItemGroup>

  <ItemGroup>
    <PackageReference Include="Microsoft.EntityFrameworkCore.SqlServer" Version="8.0.0" />
  </ItemGroup>

</Project>
```

`Boundaries.SqlServer` is the only project in the solution that knows EF Core exists.
`Boundaries.Json` is the only project that knows Newtonsoft exists. Neither leaks its
package reference to anything that references it — `IBatchRepositoryPort` never mentions
`DbContext`, and `IJsonSerializer` never mentions `JsonConvert`.

## Api.Digitalization.csproj — the assembly point

```xml
<Project Sdk="Microsoft.NET.Sdk.Web">

  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
    <Nullable>enable</Nullable>
  </PropertyGroup>

  <ItemGroup>
    <ProjectReference Include="..\Core\Core.csproj" />
    <ProjectReference Include="..\Boundaries.SqlServer\Boundaries.SqlServer.csproj" />
    <ProjectReference Include="..\Boundaries.Json\Boundaries.Json.csproj" />
    <ProjectReference Include="..\Boundaries.AzureStorage\Boundaries.AzureStorage.csproj" />
  </ItemGroup>

</Project>
```

Only `Api.*` projects are allowed to reference more than one `Boundaries.*` project.
A `Boundaries.*` project referencing another `Boundaries.*` project is a violation —
technologies are composed at the assembly point, not between themselves.

## Program.cs — wiring contracts to implementations

```csharp
var builder = WebApplication.CreateBuilder(args);

// This is the only place in the solution where a contract is paired
// with a concrete implementation. Nothing in Core or any Boundary
// knows this pairing exists.
builder.Services.AddScoped<IBatchRepositoryPort, BatchRepository>();
builder.Services.AddScoped<IWorkflowRepositoryPort, WorkflowRepository>();
builder.Services.AddScoped<IJsonSerializer, JsonSerializer>();
builder.Services.AddScoped<IPageStoragePort, PageStorageAdapter>();

builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("Default")));

var app = builder.Build();
app.MapControllers();
app.Run();
```

## Two APIs sharing the same Boundaries

`Api.Integration` needs the same persistence as `Api.Digitalization` but exposes a
smaller, partner-facing surface. It references the same `Boundaries.SqlServer` and
`Boundaries.Json` projects — no code is duplicated, no second implementation is written.

```xml
<!-- Api.Integration.csproj -->
<ItemGroup>
  <ProjectReference Include="..\Core\Core.csproj" />
  <ProjectReference Include="..\Boundaries.SqlServer\Boundaries.SqlServer.csproj" />
  <ProjectReference Include="..\Boundaries.Json\Boundaries.Json.csproj" />
  <!-- Does not reference Boundaries.AzureStorage — this API never touches page storage -->
</ItemGroup>
```

```csharp
// Api.Integration/Program.cs
builder.Services.AddScoped<IBatchRepositoryPort, BatchRepository>();
builder.Services.AddScoped<IJsonSerializer, JsonSerializer>();
// Same implementations as Api.Digitalization. Same Core. Different exposure.
```

## What a violation looks like

If `Core` ever adds a `<PackageReference Include="Microsoft.EntityFrameworkCore" />`,
every project in the solution now transitively depends on EF Core — including a future
`Boundaries.MongoDb` that has nothing to do with SQL Server. The fix is never "be more
careful"; it is "delete the reference and let the compiler prove Core is clean again."

`Core.Tests` only references `Core.csproj`. If a test needs `DbContext` to compile,
that is the compiler telling you a repository implementation detail leaked into a
use case test — the test should depend on `IBatchRepositoryPort` and a hand-written
fake, not on EF Core.

```csharp
// Core.Tests/UseCases/CreateBatchTests.cs
public class FakeBatchRepository : IBatchRepositoryPort
{
    public List<Batch> Saved { get; } = new();

    public BatchCreateResponse Persist(CreateBatchRequest req)
    {
        var batch = new Batch(Saved.Count + 1, req.WorkflowId, req.ClientId);
        Saved.Add(batch);
        return new BatchCreateResponse(batch);
    }
    // ... remaining IBatchRepositoryPort members
}

[Fact]
public void CreateBatch_persists_and_returns_the_new_batch()
{
    var repo = new FakeBatchRepository();
    var useCase = new CreateBatch(new StubCreateBatchPort(), repo, new StubWorkflowRepository());

    var result = useCase.Execute();

    Assert.True(result.HasValue);
    Assert.Single(repo.Saved);
}
```

No EF Core, no SQL Server, no Docker container — the test proves the use case's
behavior using nothing but Core.
