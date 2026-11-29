# Azure Functions Tests

## Purpose and place in the repository

This .NET 8 xUnit project tests the HTTP-facing parts of the Wallet System API. It sits alongside `tests/Core.Tests` and references the Azure Functions and Core projects; the tests isolate function and error-handling behavior using mocks rather than connecting to a database.

## Main parts and tested interfaces

- **Expense functions** (`Expenses/ExpenseFuctionsTest.cs`, `Expenses/CreateExpenseRequestJsonTest.cs`): check that `ExpenseFunctions` maps a create request into an `ExpenseCreation`, and that search calls `IExpenseManager.FindAsync` with query parameters and returns JSON. The request model’s property values are also checked.
- **API documentation endpoints** (`ApiDocumentations/ApiDocumentationsFunctionsTest.cs`): check that `ApiDocumentationsFunctions` returns the OpenAPI YAML and Swagger UI files with their expected content types.
- **Problem details** (`ExceptionHandling/`): check the `ProblemDetails` fields and `ProblemDetailsOptions` converter registration, conversion, and duplicate-registration behavior.
- **Exception converters** (`Expenses/ProblemDetailsConverters/`, `Expenses/Users/ProblemDetailsConverters/`): check the problem title, status, and detail produced for expense validation exceptions and a missing user.

## Build and test

Run the project’s tests from the repository root:

```sh
dotnet test tests/AzureFunctions.Tests/WalletSystem.AzureFunctions.Tests.csproj
```

The project can also be built with `dotnet build` against its `.csproj`. CI uses .NET 8 and runs restore, build, and test commands for the C# projects.

## Dependencies

The tests use xUnit and `Microsoft.NET.Test.Sdk`, Moq for test doubles, and FluentAssertions for assertions. `coverlet.collector` is included for coverage collection. Project references provide the Azure Functions and Core types under test.
