# C# — Extended API Examples

## JWT + Swagger configuration in Startup (never in controllers)

```csharp
public class Startup
{
    public void ConfigureServices(IServiceCollection services)
    {
        // JWT — configured once, applied via [Authorize] on controllers
        services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
            .AddJwtBearer(options =>
            {
                options.TokenValidationParameters = new TokenValidationParameters
                {
                    ValidateIssuer = true,
                    ValidateAudience = true,
                    ValidateLifetime = true,
                    ValidateIssuerSigningKey = true,
                    ValidIssuer = Configuration["Jwt:Issuer"],
                    ValidAudience = Configuration["Jwt:Audience"],
                    IssuerSigningKey = new SymmetricSecurityKey(
                        Encoding.UTF8.GetBytes(Configuration["Jwt:Key"]))
                };
            });

        // Swagger — configured once, reflects controller doc comments
        services.AddSwaggerGen(c =>
        {
            c.SwaggerDoc("v1", new OpenApiInfo
            {
                Title = "Digitalization API",
                Version = "v1"
            });

            // Include XML doc comments in Swagger output
            var xmlFile = $"{Assembly.GetExecutingAssembly().GetName().Name}.xml";
            var xmlPath = Path.Combine(AppContext.BaseDirectory, xmlFile);
            c.IncludeXmlComments(xmlPath);

            // Tell Swagger that JWT is required
            c.AddSecurityDefinition("Bearer", new OpenApiSecurityScheme
            {
                Name = "Authorization",
                Type = SecuritySchemeType.Http,
                Scheme = "bearer",
                BearerFormat = "JWT",
                In = ParameterLocation.Header,
                Description = "Enter your JWT token."
            });

            c.AddSecurityRequirement(new OpenApiSecurityRequirement
            {
                {
                    new OpenApiSecurityScheme
                    {
                        Reference = new OpenApiReference
                        {
                            Type = ReferenceType.SecurityScheme,
                            Id = "Bearer"
                        }
                    },
                    Array.Empty<string>()
                }
            });
        });

        // DI — wire contracts to Boundaries
        services.AddScoped<ICreateBatchRepository, BatchRepository>();
        services.AddScoped<IFindBatchByIdRepository, BatchRepository>();
        services.AddScoped<IReleaseBatchRepository, BatchRepository>();
    }

    public void Configure(IApplicationBuilder app)
    {
        app.UseAuthentication();
        app.UseAuthorization();

        app.UseSwagger();
        app.UseSwaggerUI(c => c.SwaggerEndpoint("/swagger/v1/swagger.json", "v1"));

        app.UseRouting();
        app.UseEndpoints(e => e.MapControllers());
    }
}
```

## Full controller with Swagger annotations

```csharp
/// <summary>
/// Exposes batch management operations.
/// All operations require a valid JWT token unless noted otherwise.
/// </summary>
[ApiController]
[Route("api/batches")]
[Authorize]
[Produces("application/json")]
public sealed class BatchController : ControllerBase
{
    private readonly ICreateBatchRepository _createBatchRepo;
    private readonly IWorkflowRepositoryPort _workflowRepo;
    private readonly IFindBatchByIdRepository _findBatchRepo;
    private readonly IReleaseBatchRepository _releaseBatchRepo;

    public BatchController(
        ICreateBatchRepository createBatchRepo,
        IWorkflowRepositoryPort workflowRepo,
        IFindBatchByIdRepository findBatchRepo,
        IReleaseBatchRepository releaseBatchRepo)
    {
        _createBatchRepo = createBatchRepo;
        _workflowRepo = workflowRepo;
        _findBatchRepo = findBatchRepo;
        _releaseBatchRepo = releaseBatchRepo;
    }

    /// <summary>Creates a new batch for the given workflow.</summary>
    /// <param name="request">Batch creation data.</param>
    /// <returns>The created batch.</returns>
    /// <response code="201">Batch created successfully.</response>
    /// <response code="400">Validation failed. See messages for details.</response>
    /// <response code="401">Missing or invalid JWT token.</response>
    /// <response code="500">Unexpected error during creation.</response>
    [HttpPost]
    [ProducesResponseType(typeof(BatchCreateResponse), StatusCodes.Status201Created)]
    [ProducesResponseType(typeof(IEnumerable<string>), StatusCodes.Status400BadRequest)]
    [ProducesResponseType(StatusCodes.Status401Unauthorized)]
    [ProducesResponseType(StatusCodes.Status500InternalServerError)]
    public IActionResult Create([FromBody] CreateBatchRequest request)
    {
        var port = new HttpCreateBatchPort(request);
        var useCase = new CreateBatch(port, _createBatchRepo, _workflowRepo);

        return useCase.Execute().Match(
            some: response => (IActionResult)CreatedAtAction(
                nameof(GetById),
                new { id = response.CreatedBatch.Id },
                response),
            none: err => err.Kind switch
            {
                CreateBatchError.ErrorKind.Validation =>
                    BadRequest(err.Messages),
                CreateBatchError.ErrorKind.Execution =>
                    StatusCode(StatusCodes.Status500InternalServerError, err.Cause?.Message),
                _ => StatusCode(StatusCodes.Status500InternalServerError)
            });
    }

    /// <summary>Retrieves a batch by its identifier.</summary>
    /// <param name="id">The batch identifier.</param>
    /// <returns>The batch matching the given identifier.</returns>
    /// <response code="200">Batch found.</response>
    /// <response code="401">Missing or invalid JWT token.</response>
    /// <response code="404">No batch found with the given identifier.</response>
    /// <response code="500">Unexpected error during retrieval.</response>
    [HttpGet("{id:long}")]
    [ProducesResponseType(typeof(GetBatchByIdResponse), StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status401Unauthorized)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    [ProducesResponseType(StatusCodes.Status500InternalServerError)]
    public IActionResult GetById(long id)
    {
        var port = new HttpGetBatchByIdPort(id);
        var useCase = new GetBatchById(_findBatchRepo, port);

        return useCase.Execute().Match(
            some: response => response.Success
                ? (IActionResult)Ok(response)
                : NotFound(),
            none: err => StatusCode(StatusCodes.Status500InternalServerError, err.Cause?.Message));
    }

    /// <summary>
    /// Releases a batch, making its documents available downstream.
    /// Requires the Release role in addition to authentication.
    /// </summary>
    /// <param name="id">The batch identifier.</param>
    /// <response code="200">Batch released successfully.</response>
    /// <response code="400">Batch cannot be released in its current state.</response>
    /// <response code="401">Missing or invalid JWT token.</response>
    /// <response code="403">Authenticated but missing the Release role.</response>
    /// <response code="500">Unexpected error during release.</response>
    [HttpPatch("{id:long}/release")]
    [Authorize(Roles = "Release")]
    [ProducesResponseType(StatusCodes.Status200OK)]
    [ProducesResponseType(typeof(IEnumerable<string>), StatusCodes.Status400BadRequest)]
    [ProducesResponseType(StatusCodes.Status401Unauthorized)]
    [ProducesResponseType(StatusCodes.Status403Forbidden)]
    [ProducesResponseType(StatusCodes.Status500InternalServerError)]
    public IActionResult Release(long id)
    {
        var port = new HttpReleaseBatchPort(id, User);
        var useCase = new ReleaseBatch(_releaseBatchRepo, port);

        return useCase.Execute().Match(
            some: _ => (IActionResult)Ok(),
            none: err => err.Kind switch
            {
                ReleaseBatchError.ErrorKind.Validation =>
                    BadRequest(err.Messages),
                ReleaseBatchError.ErrorKind.Execution =>
                    StatusCode(StatusCodes.Status500InternalServerError, err.Cause?.Message),
                _ => StatusCode(StatusCodes.Status500InternalServerError)
            });
    }
}
```

## Integration API — same use cases, different exposure

```csharp
/// <summary>
/// Batch operations exposed for external integration partners.
/// Authentication via API key header X-Api-Key.
/// </summary>
[ApiController]
[Route("integration/v1/batches")]
[ServiceFilter(typeof(ApiKeyAuthFilter))]  // different auth mechanism
[Produces("application/json")]
public sealed class BatchIntegrationController : ControllerBase
{
    private readonly ICreateBatchRepository _createBatchRepo;
    private readonly IWorkflowRepositoryPort _workflowRepo;

    public BatchIntegrationController(
        ICreateBatchRepository createBatchRepo,
        IWorkflowRepositoryPort workflowRepo)
    {
        _createBatchRepo = createBatchRepo;
        _workflowRepo = workflowRepo;
    }

    /// <summary>Creates a batch via integration channel.</summary>
    /// <response code="201">Batch created.</response>
    /// <response code="400">Invalid request.</response>
    /// <response code="401">Invalid or missing API key.</response>
    [HttpPost]
    [ProducesResponseType(typeof(BatchCreateResponse), StatusCodes.Status201Created)]
    [ProducesResponseType(StatusCodes.Status400BadRequest)]
    [ProducesResponseType(StatusCodes.Status401Unauthorized)]
    public IActionResult Create([FromBody] CreateBatchRequest request)
    {
        // Same use case as Api.Digitalization — zero duplication of business logic
        var port = new HttpCreateBatchPort(request);
        var useCase = new CreateBatch(port, _createBatchRepo, _workflowRepo);

        return useCase.Execute().Match(
            some: response => (IActionResult)Created(
                $"integration/v1/batches/{response.CreatedBatch.Id}", response),
            none: err => err.Kind switch
            {
                CreateBatchError.ErrorKind.Validation => BadRequest(err.Messages),
                _ => StatusCode(StatusCodes.Status500InternalServerError)
            });
    }
}
```
