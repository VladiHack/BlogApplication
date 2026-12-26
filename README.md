# Blog Application

![.NET 8](https://img.shields.io/badge/.NET%208-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![Entity Framework Core](https://img.shields.io/badge/EF%20Core-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white) ![xUnit](https://img.shields.io/badge/xUnit-333333?style=flat-square&logo=dotnet&logoColor=white)

An ASP.NET Core MVC application for managing blog content, using a service layer, Razor views and SQL Server.

## Features

- Blog posts and categories
- Comments and user management
- MVC views and application services
- An xUnit test project

## Getting started

Install the .NET 8 SDK and prepare a local SQL Server database.

```bash
git clone https://github.com/VladiHack/BlogApplication.git
cd BlogApplication
dotnet restore BlogApplication/BlogApplication.csproj
```

Review the configuration in `BlogApplication/Models/BlogDbContext.cs` and the application's settings. Use a disposable local development database: the application applies Entity Framework migrations on startup.

```bash
dotnet run --project BlogApplication/BlogApplication.csproj
```

Open the local address shown in the console.

## Tests

```bash
dotnet test BlogApplication.Tests/BlogApplication.Tests.csproj
```

## Project structure

| Directory | Purpose |
| --- | --- |
| `BlogApplication/Controllers/` | MVC controllers |
| `BlogApplication/Services/` | Application logic |
| `BlogApplication/Entities/` | Domain entities |
| `BlogApplication/Views/` | Razor views |
| `BlogApplication/Migrations/` | Database migrations |
| `BlogApplication.Tests/` | Test project |


---

[More projects by Vladimir Boychev](https://github.com/VladiHack)
