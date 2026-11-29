<!-- module: src/AzureFunctions -->
# Azure Functions

## Purpose and place in the repository

This .NET 8 Azure Functions v4 module exposes the Wallet System expense API over HTTP. It translates HTTP requests and responses at the boundary, while delegating expense operations to `WalletSystem.Core` and persistence setup to `WalletSystem.Sql`.

## Main parts and HTTP interfaces

`Program` configures the Functions web application, registers persistence and core services, sets up Application Insights and problem-details converters, initializes the database, and starts the host. `host.json` sets the HTTP route prefix to an empty string.

| Method and route | Behavior |
| --- | --- |
| `POST /api/Expenses/Create` | Reads an expense request, converts its currency and type to enums, and calls `IExpenseManager.CreateAsync`. Returns `200 OK` on success. |
| `GET /api/Expenses/search` | Reads optional `UserId`, `SortBy`, and `SortOption` query parameters, calls `IExpenseManager.FindAsync`, and returns a JSON array of expense details. |
| `GET /api/api.yaml` | Returns the module’s OpenAPI YAML document as `text/yaml`. |
| `GET /api` | Serves the Swagger UI HTML page. |

The expense functions are anonymous HTTP triggers. The create request model contains amount, currency code, date, description, expense type, and user ID. Search results contain amount value and currency, date, description, type, and user full name.

`ExceptionHandlingMiddleware` converts exceptions into `application/problem+json` responses. Registered converters map expense validation exceptions to `422 Unprocessable Content` and missing users to `404 Not Found`. Unmapped exceptions produce a `500` response; detailed exception text is included in development, with a generic message otherwise. `ProblemDetailsOptions` exposes converter registration and exact exception-type lookup.

`ApiDocumentations/API.yaml` describes the HTTP API. The Swagger UI page loads Swagger UI v3 assets from `unpkg.com` and points to `/api/api.yaml`.

## Build, run, and test

Build the module with:

```sh
dotnet build src/AzureFunctions/WalletSystem.AzureFunctions.csproj
```

The `AzureFunctions` launch profile in `Properties/launchSettings.json` specifies port `7159`, opens `/api`, and sets a LocalDB connection string for development. The repository does not document a separate run command.

Run the module’s xUnit tests with:

```sh
dotnet test tests/AzureFunctions.Tests/WalletSystem.AzureFunctions.Tests.csproj
```

The tests cover API documentation functions, expense functions and request models, problem-details behavior, and error converters.

## Dependencies

The project uses the Azure Functions isolated worker and HTTP extensions, ASP.NET Core, and Application Insights. It references `WalletSystem.Core` and `WalletSystem.Sql`; its OpenAPI document and Swagger UI HTML are copied to the build output.
