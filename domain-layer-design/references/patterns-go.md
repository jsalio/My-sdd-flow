# Go Reference Patterns

## Full use case template

```go
package usecases

import (
    "errors"
    "strings"
    "your-module/contracts"
)

// CreateBatch encapsulates the business logic for creating a batch.
// It depends exclusively on contracts (interfaces), never on concrete implementations.
//
// Side effect: if the workflow auto_name contains %BatchNumber%,
// the batch name is updated after creation.
type CreateBatch struct {
    port         contracts.CreateBatchPort
    batchRepo    contracts.BatchRepositoryPort
    workflowRepo contracts.WorkflowRepositoryPort
}

// NewCreateBatch constructs the use case. Returns an error if any dependency is nil.
func NewCreateBatch(
    port contracts.CreateBatchPort,
    batchRepo contracts.BatchRepositoryPort,
    workflowRepo contracts.WorkflowRepositoryPort,
) (*CreateBatch, error) {
    if port == nil || batchRepo == nil || workflowRepo == nil {
        return nil, errors.New("all dependencies are required")
    }
    return &CreateBatch{port, batchRepo, workflowRepo}, nil
}

// Execute is the single public entry point.
//
// Returns (response, nil) on success.
// Returns (zero, *CreateBatchError) with Kind == ValidationError if preconditions fail.
// Returns (zero, *CreateBatchError) with Kind == ExecutionError if the repository fails.
func (uc *CreateBatch) Execute() (contracts.BatchCreateResponse, *CreateBatchError) {
    req := uc.port.BuildRequest()

    if msgs := uc.validate(req); len(msgs) > 0 {
        return contracts.BatchCreateResponse{}, newValidationError(msgs)
    }

    response, err := uc.batchRepo.Persist(req)
    if err != nil {
        return contracts.BatchCreateResponse{}, newExecutionError(err)
    }

    if strings.Contains(response.CreatedBatch.Workflow.AutoName, "%BatchNumber%") {
        response, err = uc.batchRepo.UpdateBatchName(response.CreatedBatch.ID)
        if err != nil {
            return contracts.BatchCreateResponse{}, newExecutionError(err)
        }
    }

    log := contracts.BuildActionLog("Batch created", contracts.BatchCreated, response.CreatedBatch.ID)
    if err := uc.batchRepo.LogAction(log); err != nil {
        return contracts.BatchCreateResponse{}, newExecutionError(err)
    }

    return response, nil
}

// validate is unexported. The caller cannot reach it.
func (uc *CreateBatch) validate(req contracts.CreateBatchRequest) []string {
    var msgs []string
    if strings.TrimSpace(req.WorkflowID) == "" {
        msgs = append(msgs, "workflow_id is required")
    }
    if strings.TrimSpace(req.ClientID) == "" {
        msgs = append(msgs, "client_id is required")
    }
    if !uc.workflowRepo.Exists(req.WorkflowID) {
        msgs = append(msgs, "workflow not found")
    }
    return msgs
}
```

## Domain error type

```go
package usecases

import "strings"

type ErrorKind int

const (
    ValidationError ErrorKind = iota
    ExecutionError
)

// CreateBatchError is the domain-specific error for this use case.
// Inspect Kind before deciding how to respond.
type CreateBatchError struct {
    Kind     ErrorKind
    Messages []string
    Cause    error
}

func (e *CreateBatchError) Error() string {
    if e.Cause != nil {
        return e.Cause.Error()
    }
    return strings.Join(e.Messages, "; ")
}

func newValidationError(msgs []string) *CreateBatchError {
    return &CreateBatchError{Kind: ValidationError, Messages: msgs}
}

func newExecutionError(cause error) *CreateBatchError {
    return &CreateBatchError{Kind: ExecutionError, Cause: cause}
}
```

## Ports

```go
package contracts

type CreateBatchPort interface {
    BuildRequest() CreateBatchRequest
}

type BatchRepositoryPort interface {
    Persist(req CreateBatchRequest) (BatchCreateResponse, error)
    UpdateBatchName(id string) (BatchCreateResponse, error)
    LogAction(log BatchActionLog) error
}

type WorkflowRepositoryPort interface {
    Exists(workflowID string) bool
}
```

## Caller (HTTP handler)

```go
func (h *BatchHandler) Create(w http.ResponseWriter, r *http.Request) {
    port := NewHttpCreateBatchPort(r)
    uc, err := usecases.NewCreateBatch(port, h.batchRepo, h.workflowRepo)
    if err != nil {
        writeJSON(w, http.StatusInternalServerError, err.Error())
        return
    }

    response, batchErr := uc.Execute()
    if batchErr != nil {
        switch batchErr.Kind {
        case usecases.ValidationError:
            writeJSON(w, http.StatusBadRequest, batchErr.Messages)
        case usecases.ExecutionError:
            writeJSON(w, http.StatusInternalServerError, batchErr.Error())
        }
        return
    }

    writeJSON(w, http.StatusCreated, response)
}
```
