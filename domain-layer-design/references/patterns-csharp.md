# C# Reference Patterns

## Full use case template

```csharp
using Optional;
using System.Collections.Generic;

namespace Core.UseCases.Batches
{
    /// <summary>
    /// Creates a new batch for the given workflow.
    /// Side effect: if the workflow auto-name contains %BatchNumber%,
    /// the batch name is updated after creation.
    /// </summary>
    public sealed class CreateBatch
    {
        private readonly ICreateBatchPort _port;
        private readonly IBatchRepositoryPort _batchRepo;
        private readonly IWorkflowRepositoryPort _workflowRepo;

        /// <summary>
        /// Initializes the use case with its required dependencies.
        /// </summary>
        public CreateBatch(
            ICreateBatchPort port,
            IBatchRepositoryPort batchRepo,
            IWorkflowRepositoryPort workflowRepo)
        {
            _port = port ?? throw new ArgumentNullException(nameof(port));
            _batchRepo = batchRepo ?? throw new ArgumentNullException(nameof(batchRepo));
            _workflowRepo = workflowRepo ?? throw new ArgumentNullException(nameof(workflowRepo));
        }

        /// <summary>
        /// Executes the batch creation.
        /// Returns Some(response) on success.
        /// Returns None(CreateBatchError.Validation) if preconditions fail.
        /// Returns None(CreateBatchError.Execution) if the repository fails.
        /// </summary>
        public Option<BatchCreateResponse, CreateBatchError> Execute()
        {
            var request = _port.BuildRequest();

            var errors = Validate(request);
            if (errors.Any())
                return Option.None<BatchCreateResponse, CreateBatchError>(
                    CreateBatchError.FromValidation(errors));

            try
            {
                var response = _batchRepo.Persist(request);

                if (response.CreatedBatch.Workflow.AutoName.Contains("%BatchNumber%"))
                    response = _batchRepo.UpdateBatchName(response.CreatedBatch.Id).OperationResult;

                _batchRepo.LogAction(BatchActionLog.Build(
                    "Batch created", BatchActionLogEvent.BatchCreated, response.CreatedBatch.Id));

                return Option.Some<BatchCreateResponse, CreateBatchError>(response);
            }
            catch (TimeoutException e)
            {
                return Option.None<BatchCreateResponse, CreateBatchError>(
                    CreateBatchError.FromExecution(e));
            }
        }

        private IEnumerable<string> Validate(CreateBatchRequest request)
        {
            var errors = new List<string>();
            if (string.IsNullOrWhiteSpace(request.WorkflowId))
                errors.Add("WorkflowId is required");
            if (string.IsNullOrWhiteSpace(request.ClientId))
                errors.Add("ClientId is required");
            if (!_workflowRepo.Exists(request.WorkflowId))
                errors.Add("Workflow not found");
            return errors;
        }
    }
}
```

## Domain error type

```csharp
public sealed class CreateBatchError
{
    public enum ErrorKind { Validation, Execution }

    public ErrorKind Kind { get; }
    public IReadOnlyList<string> Messages { get; }
    public Exception Cause { get; }

    private CreateBatchError(ErrorKind kind, IReadOnlyList<string> messages = null, Exception cause = null)
    {
        Kind = kind;
        Messages = messages ?? Array.Empty<string>();
        Cause = cause;
    }

    public static CreateBatchError FromValidation(IEnumerable<string> messages)
        => new(ErrorKind.Validation, messages.ToList());

    public static CreateBatchError FromExecution(Exception cause)
        => new(ErrorKind.Execution, cause: cause);
}
```

## Input port

```csharp
public interface ICreateBatchPort
{
    CreateBatchRequest BuildRequest();
}

public record CreateBatchRequest(string WorkflowId, string Description, string ClientId);
```

## Caller (HTTP handler)

```csharp
public IActionResult Create([FromBody] CreateBatchBody body)
{
    var port = new HttpCreateBatchPort(body);
    var uc = new CreateBatch(port, _batchRepo, _workflowRepo);

    return uc.Execute().Match(
        some: response => CreatedAtAction(nameof(GetById), new { id = response.CreatedBatch.Id }, response),
        none: err => err.Kind switch
        {
            CreateBatchError.ErrorKind.Validation => BadRequest(err.Messages),
            CreateBatchError.ErrorKind.Execution  => StatusCode(500, err.Cause?.Message),
            _ => StatusCode(500)
        });
}
```
