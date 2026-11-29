# Core

`src/Core` is the .NET 8 class library containing the wallet system’s expense and user business logic. It is referenced by the Azure Functions and SQL projects, which use its models and service contracts to connect API requests to data access.

## Main parts and public interfaces

- **Expenses** (`WalletSystem.Expenses`) defines `Expense`, `Amount`, `ExpenseType`, `ExpenseCreation`, and `ExpenseQuery`. `IExpenseManager` exposes `CreateAsync` and `FindAsync`; `IExpenseRepository` defines the storage operations the manager uses.
- **Users** (`WalletSystem.Expenses.Users`) defines `User` and `UserQuery`. `IUserManager.FindByIdAsync` retrieves a user through `IUserRepository`; if none is found, the manager throws `UserNotFoundException`.
- **Expense validation** (`WalletSystem.Expenses.RulesValidator`) exposes `IExpenseRulesValidator` and `IExpenseRuleCheck<T>`. The registered rules reject currency mismatches, future dates, dates more than three months old, duplicates, and blank descriptions, using a distinct exception for each failure.
- **Shared types and helpers** include the `Currency` enum, `ISystemClock` and its `SystemClock` implementation, and `CompositionRoot.AddCore(IServiceCollection)` for service registration.

`ExpenseManager.CreateAsync` loads the user, checks for an existing expense with the same amount, date, and user, validates the request, and then calls the repository to add it. `FindAsync` forwards the query to the repository. `AddCore` registers the managers, validation rules and validator, and system clock; repository implementations are not registered there.

## Build and test

Build the library with:

```sh
dotnet build src/Core/WalletSystem.Core.csproj
```

Run the Core xUnit tests with:

```sh
dotnet test tests/Core.Tests/WalletSystem.Core.Tests.csproj
```

## Dependencies

The Core project targets `net8.0` with nullable reference types and implicit usings enabled. Its direct package dependency is `Microsoft.Extensions.DependencyInjection.Abstractions` 8.0.0.
