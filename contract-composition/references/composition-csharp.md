# C# — Extended Composition Examples

## Atomic capabilities with generics

```csharp
/// <summary>
/// Retrieves a single entity by its identifier.
/// </summary>
public interface IFindById<T>
{
    T FindById(long id);
}

/// <summary>
/// Stores a new entity and returns the creation result.
/// </summary>
public interface IPersist<TRequest, TResponse>
{
    TResponse Persist(TRequest request);
}

/// <summary>
/// Records a business action that occurred on an entity.
/// </summary>
public interface ILogAction
{
    BatchActionLog LogAction(BatchActionLog log);
}

/// <summary>
/// Checks whether an entity matching a condition exists.
/// </summary>
public interface IExists<T>
{
    bool Exists(Expression<Func<T, bool>> expression);
}

/// <summary>
/// Updates the name of a batch after creation.
/// </summary>
public interface IUpdateBatchName
{
    BasicOperationResponse<BatchCreateResponse> UpdateBatchName(long batchId);
}

/// <summary>
/// Updates the status of a batch.
/// </summary>
public interface IUpdateBatchStatus
{
    UpdateBatchStatusResponse Update(UpdateBatchStatusRequest request);
}
```

## Use case contracts — composed

```csharp
/// <summary>
/// Storage contract for CreateBatch.
/// Declares exactly what that operation needs — nothing more.
/// </summary>
public interface ICreateBatchRepository
    : IPersist<BatchCreateRequest, BatchCreateResponse>,
      IUpdateBatchName,
      ILogAction
{ }

/// <summary>
/// Storage contract for FindBatchById.
/// </summary>
public interface IFindBatchByIdRepository
    : IFindById<Batch>
{ }

/// <summary>
/// Storage contract for GetBatchById.
/// FindById + volume path is all this operation needs.
/// </summary>
public interface IGetBatchByIdRepository
    : IFindById<Batch>,
      IGetVolumePath
{ }

/// <summary>
/// Storage contract for ReleaseBatch.
/// </summary>
public interface IReleaseBatchRepository
    : IFindById<Batch>,
      IUpdateBatchStatus,
      ILogAction
{ }
```

## One implementation — all contracts

```csharp
/// <summary>
/// Concrete batch repository.
/// Implements all batch contracts. One class, one place to maintain.
/// </summary>
public class BatchRepository
    : ICreateBatchRepository,
      IFindBatchByIdRepository,
      IGetBatchByIdRepository,
      IReleaseBatchRepository
{
    private readonly IDbContext _db;

    public BatchRepository(IDbContext db)
    {
        _db = db ?? throw new ArgumentNullException(nameof(db));
    }

    public BatchCreateResponse Persist(BatchCreateRequest request) { ... }
    public BasicOperationResponse<BatchCreateResponse> UpdateBatchName(long id) { ... }
    public BatchActionLog LogAction(BatchActionLog log) { ... }
    public Batch FindById(long id) { ... }
    public string GetVolumePath(long batchId) { ... }
    public UpdateBatchStatusResponse Update(UpdateBatchStatusRequest request) { ... }
}
```

## Registration in DI container

```csharp
// Each use case gets exactly its contract — not the full repository
services.AddScoped<ICreateBatchRepository, BatchRepository>();
services.AddScoped<IFindBatchByIdRepository, BatchRepository>();
services.AddScoped<IGetBatchByIdRepository, BatchRepository>();
services.AddScoped<IReleaseBatchRepository, BatchRepository>();
```

## What the use case constructor looks like

```csharp
// Before: parameter type hides what CreateBatch actually needs
public CreateBatch(IBatchRepositoryPort repo) // 30 methods, 3 used

// After: parameter type IS the documentation
public CreateBatch(ICreateBatchRepository repo) // exactly 3 methods
```
