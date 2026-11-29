# WalletSystem Documentation

WalletSystem is a .NET 8 expense-management API organized around an Azure Functions HTTP layer, Core business logic, and SQL Server persistence. This index covers the application modules and their associated test projects.

- [Azure Functions](src-AzureFunctions.md) — HTTP API endpoints, startup configuration, and error responses.
- [Core](src-Core.md) — expense and user business logic, validation, and repository contracts.
- [SQL Persistence](src-Sql.md) — Entity Framework Core SQL Server repositories and database configuration.
- [Azure Functions Tests](tests-AzureFunctions.Tests.md) — API endpoint, documentation, and problem-details tests.
- [Core Tests](tests-Core.Tests.md) — core expense, user, validation, and clock tests.
