<!-- module: tests/Core.Tests -->
# Core.Tests

`tests/Core.Tests` is the xUnit test project for the WalletSystem core library, which contains expense and user logic, validation rules, and shared helpers. The project references `src/Core/WalletSystem.Core.csproj`; the repository’s API and persistence modules sit alongside Core under `src/`.

## Main parts

- `Expenses/Domain` tests expense amounts, models, queries, and creation requests; `Expenses/ExpenseManagerTest.cs` checks create and search workflows.
- `Expenses/RulesValidator` tests validation requests, rule orchestration, individual rules, and their exceptions. Cases cover currency mismatch, future or old dates, duplicates, and missing descriptions.
- `Expenses/Users` tests user models and queries, lookup behavior, and the not-found exception.
- `Helpers/SystemClock` tests that the clock returns the current UTC time.

## Interfaces exercised

The tests cover Core’s expense manager (`IExpenseManager.CreateAsync` and `FindAsync`), user manager (`IUserManager.FindByIdAsync`), validation interfaces (`IExpenseRulesValidator.Validate` and `IExpenseRuleCheck<T>.Check`), and clock abstraction (`ISystemClock.UtcNow`). Manager tests use mocked repository and collaborator interfaces, including `IExpenseRepository` and `IUserRepository`.

## Build and test

Run from the repository root:

```sh
dotnet build tests/Core.Tests/WalletSystem.Core.Tests.csproj
dotnet test tests/Core.Tests/WalletSystem.Core.Tests.csproj
```

The project targets .NET 8 and is run with the xUnit test runner. The repository’s .NET CI workflow restores, builds, and tests its C# projects.

## Dependencies

The test project uses xUnit 2.6.6, Microsoft.NET.Test.Sdk 17.9.0, FluentAssertions 6.12.0, and Moq 4.20.70. It also references xunit.runner.visualstudio 2.5.6 and coverlet.collector 6.0.0; both are marked private assets.
