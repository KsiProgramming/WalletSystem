<!-- module: src/Sql -->
# SQL Persistence Module

`src/Sql` provides the API’s SQL Server persistence layer. It implements the repository contracts defined in `src/Core`, and the Azure Functions host registers it during startup. The module targets .NET 8 and uses Entity Framework Core with its SQL Server provider.

## Main parts and interfaces

- **`CompositionRoot`** (`WalletSystem` namespace) exposes `AddPersistence(IServiceCollection, IConfiguration)`. It requires the `WalletSystem_SQL_CONNECTIONSTRING` setting, configures `WalletSystemDbContext` for SQL Server, and registers `IExpenseRepository` and `IUserRepository` with scoped lifetimes.
- **`WalletSystemDbContext`** (`WalletSystem.Sql` namespace) exposes `Users`, `Expenses`, and `Currencies` DbSets and applies the module’s EF model configurations.
- **`ExpenseRepository`** implements `IExpenseRepository`: `AddAsync` saves an expense; `FindAsync` filters by optional amount, date, and user ID, applies the requested amount or date sort, and maps results to core `Expense` objects.
- **`UsersRepository`** implements `IUserRepository`: `FindAsync` optionally filters by user ID and maps results to core `User` objects.
- **`DataModels` and `DataConfigurations`** define the persistence entities and SQL table mappings for users, currencies, expenses, and expense types. Configurations include column types, keys, relationships, indexes, and seed data for currencies, expense types, and users.

The Azure Functions host calls `AddPersistence` and then `InitialzeDatabase` at startup. That initializer calls `EnsureDeleted()` followed by `EnsureCreated()` on the database context.

## Build and run

Build the module from the repository root:

```sh
dotnet build src/Sql/WalletSystem.Sql.csproj
```

This is a persistence library, not a standalone application. The Azure Functions host uses it to connect to SQL Server; configure `WalletSystem_SQL_CONNECTIONSTRING` for that host. The repository’s CI restores dependencies, builds projects, and runs `dotnet test`; there is no dedicated SQL module test project.

## Dependencies

The project references `WalletSystem.Core` and NuGet packages `Microsoft.EntityFrameworkCore` and `Microsoft.EntityFrameworkCore.SqlServer` (both version `8.0.3`).
