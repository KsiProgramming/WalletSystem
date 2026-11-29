# SQL Persistence Module

`src/Sql` provides SQL Server persistence for the wallet API. It implements the expense and user repository interfaces defined in `src/Core`, and is registered by the application composition root.

## Main parts and interfaces

- **`CompositionRoot`** exposes `AddPersistence(IServiceCollection, IConfiguration)`, which configures `WalletSystemDbContext` with SQL Server and registers `ExpenseRepository` and `UsersRepository`. It requires the `WalletSystem_SQL_CONNECTIONSTRING` configuration value. `InitialzeDatabase(IServiceProvider)` ensures the database is deleted and recreated.
- **`WalletSystemDbContext`** exposes `Users`, `Expenses`, and `Currencies` DbSets and applies the module’s entity configurations.
- **`DataModels` and `DataConfigurations`** define persistence entities and SQL Server mappings for users, expenses, currencies, and expense types. Configurations also seed two currencies, three expense types, and two users.
- **`ExpenseRepository`** implements expense creation and search. `ExpenseDataExtensions` provides optional amount, date, and user filters; sorting by amount or date; and conversion to Core expense models.
- **`UsersRepository`** implements user lookup, optionally filtering by ID, and maps results to Core user models.

## Build and tests

The project targets .NET 8 and can be built with:

```sh
dotnet build src/Sql/WalletSystem.Sql.csproj
```

The repository’s CI restores and builds its .NET projects, then runs tests for the test projects. No dedicated test project for `src/Sql` is listed.

## Dependencies

`WalletSystem.Sql.csproj` references `WalletSystem.Core.csproj`, `Microsoft.EntityFrameworkCore` 8.0.3, and `Microsoft.EntityFrameworkCore.SqlServer` 8.0.3.
