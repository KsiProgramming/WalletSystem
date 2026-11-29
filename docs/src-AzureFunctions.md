# Azure Functions

`src/AzureFunctions` hosts the Wallet System’s HTTP API. It connects Azure Functions endpoints to the business logic in `src/Core` and persistence setup in `src/Sql`, and serves the API specification and Swagger UI.

## Main parts and interfaces

- **Expense endpoints** — `ExpenseFunctions` exposes `POST /api/Expenses/Create` to create an expense and `GET /api/Expenses/search` to search expenses. Creation accepts amount, currency code, date, description, expense type, and user ID; search returns a JSON array with amount, currency, date, description, type, and user full name. The API specification documents optional user ID, sort field (`amount` or `date`), and sort order (`asc` or `desc`) query parameters.
- **Request and response models** — `CreateExpenseRequestJson` and `SearchExpenseResponseJson` define the JSON contracts for those endpoints.
- **API documentation** — `GET /api` serves the Swagger UI, and `GET /api/api.yaml` serves `ApiDocumentations/API.yaml`. The UI loads Swagger UI assets from unpkg.
- **Exception handling** — `ExceptionHandlingMiddleware` converts configured business exceptions to RFC 7807-style problem details. `IExceptionProblemDetailsConverter<TException>` is the converter interface, and `ProblemDetailsOptions` registers converters. Unmapped exceptions produce a 500 response; the detail varies by environment.

`Program` configures the Functions HTTP application, exception middleware, Application Insights, persistence and core services, and the problem-details converters. It initializes the database before starting the host. The host uses Azure Functions v4 with the .NET 8 isolated worker.

## Build and tests

Build the module with:

```sh
dotnet build src/AzureFunctions/WalletSystem.AzureFunctions.csproj
```

The related xUnit project is `tests/AzureFunctions.Tests`. Run it with:

```sh
dotnet test tests/AzureFunctions.Tests/WalletSystem.AzureFunctions.Tests.csproj
```

The repository’s GitHub Actions workflow restores dependencies, builds the .NET projects, and runs their tests.

## Dependencies

The project references `WalletSystem.Core` and `WalletSystem.Sql`, ASP.NET Core, Azure Functions Worker and HTTP extensions, and Application Insights worker packages. The test project uses xUnit, Moq, and FluentAssertions.
