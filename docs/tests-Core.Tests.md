# Core Tests

`tests/Core.Tests` is the xUnit test project for `src/Core`, the repository’s business-logic module. It checks the core expense and user workflows, domain objects, validation rules, and system clock without requiring the API or SQL modules.

## Main parts

- `Expenses/Domain` and `Expenses/Users/Domain` test expense, amount, user, and query objects.
- `Expenses/ExpenseManagerTest.cs` and `Expenses/Users/UserManagerTest.cs` test manager behavior using mocked repositories and collaborators.
- `Expenses/RulesValidator` tests validation request helpers, validator orchestration, individual rules, and their exceptions. Cases cover currency mismatch, future or older-than-three-months dates, duplicate expenses, and missing descriptions.
- `Helpers/SystemClock` tests the clock’s UTC time.

The tests exercise Core interfaces including `IExpenseManager` (`CreateAsync` and `FindAsync`), `IUserManager` (`FindByIdAsync`), and `IExpenseRulesValidator` (`Validate`).

## Build and test

From the repository root, run:

```sh
dotnet build tests/Core.Tests/WalletSystem.Core.Tests.csproj
dotnet test tests/Core.Tests/WalletSystem.Core.Tests.csproj
```

The project targets .NET 8. CI restores and builds the repository’s .NET projects, then runs their tests.

## Dependencies

The project references `src/Core/WalletSystem.Core.csproj`. It uses xUnit with `Microsoft.NET.Test.Sdk` and the Visual Studio runner, FluentAssertions for assertions, Moq for test doubles, and Coverlet’s collector for coverage collection.
