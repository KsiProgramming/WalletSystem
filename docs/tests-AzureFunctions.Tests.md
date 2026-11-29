<!-- module: tests/AzureFunctions.Tests -->
# Azure Functions Tests

`tests/AzureFunctions.Tests` is the xUnit test project for the repository’s Azure Functions API module. It references `src/AzureFunctions` and `src/Core`, testing function endpoints and API behavior at the boundary between HTTP requests and core services.

## Main test areas

- **API documentation:** checks that the documentation endpoints return the expected YAML and Swagger UI HTML with the correct content types.
- **Exception handling:** checks `ProblemDetails` defaults and property behavior, plus converter registration and lookup in `ProblemDetailsOptions`.
- **Expenses:** checks creation request data, expense creation mapping, search query parameters and response formatting, and problem-details converters for expense rule exceptions.
- **Users:** checks the problem-details converter for user-not-found exceptions.

The tests use mocked Azure Functions request/response contexts, serializers, and managers where needed. Shared global imports provide xUnit and FluentAssertions.

## Build and test

From the repository root, run:

```sh
dotnet test tests/AzureFunctions.Tests/WalletSystem.AzureFunctions.Tests.csproj
```

The project targets .NET 8. CI restores the solution, builds each applicable C# project, then runs tests. Coverage collection is available through the project’s `coverlet.collector` dependency.

## Dependencies

The project uses xUnit and its Visual Studio runner, FluentAssertions, Moq, and Coverlet. It references the Azure Functions and Core projects; the test project is not packable.
