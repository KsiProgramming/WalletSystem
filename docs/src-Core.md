<!-- module: src/Core -->
# Core

`src/Core` is the .NET 8 class library for wallet expense and user business logic. It sits between the Azure Functions API and persistence: the API project references Core and SQL, while Core defines repository interfaces that SQL implements.

## Main parts and public interfaces

- **Expenses** (`Expenses/`): `IExpenseManager` exposes `CreateAsync(ExpenseCreation)` and `FindAsync(ExpenseQuery)`. `ExpenseManager` coordinates user lookup, duplicate checking, validation, and repository writes; searches delegate to the repository. `IExpenseRepository` is the persistence contract. Domain types include `Expense`, `Amount`, `ExpenseType`, and `ExpenseQuery`, whose optional filters include date, amount, and user ID, with amount/date sort options.
- **Validation** (`Expenses/RulesValidator/`): `IExpenseRulesValidator` validates an `ExpenseValidationRequest` by running registered `IExpenseRuleCheck` implementations. The rules reject currency mismatches, future dates, expenses more than three months old, duplicates, and blank descriptions. Failures use specific exception types in `RulesValidator/Exceptions/`.
- **Users** (`Expenses/Users/`): `IUserManager.FindByIdAsync` looks up a user through `IUserRepository`; if none is found, it throws `UserNotFoundException`. `User` includes an ID, name, and `Currency`.
- **Shared utilities**: `Currency` defines USD and RUB. `ISystemClock` and `SystemClock` provide the current UTC time used by date validation.
- **Composition** (`CompositionRoot.cs`): `IServiceCollection.AddCore()` registers the expense and user managers as scoped services, the rule checks and validator as singletons, and the system clock as a singleton. Repository implementations are registered outside Core.

## Build and tests

Build the library from the repository root:

```sh
dotnet build src/Core/WalletSystem.Core.csproj
```

Run its xUnit tests:

```sh
dotnet test tests/Core.Tests/WalletSystem.Core.Tests.csproj
```

## Dependencies

The project targets `net8.0`, enables nullable reference types and implicit usings, and directly references `Microsoft.Extensions.DependencyInjection.Abstractions` 8.0.0. The SQL module supplies the repository implementations; the Azure Functions module wires `AddCore()` together with persistence registration.
