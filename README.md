# Career Grid API

Career Grid is a JobStreet-inspired recruitment platform for applicants, employers, and administrators. Applicants discover jobs and track applications; employers manage company memberships, job postings, and hiring pipelines; administrators review companies and job publication.

This repository contains the ASP.NET Core backend. The companion React application is in `../frontend-career-grid`.

## Quick start

Install a .NET SDK capable of targeting .NET 8 and a reachable SQL Server instance. From this repository:

```powershell
dotnet restore CG.sln
dotnet build CG.sln
```

Create `CG/appsettings.Local.json` with your own database connection string. This filename is ignored by Git. Follow the [development guide](docs/development-guide.md) for a sample and migration commands.

```powershell
dotnet run --project CG/CG.csproj --launch-profile https
```

The configured HTTPS URL is `https://localhost:7265`; development Swagger is available at `/swagger`. Swagger has no business operations until controllers are implemented and mapped.

## Verification

```powershell
dotnet build CG.sln --no-restore
dotnet test CG.tests/CG.Tests.csproj --no-restore
```


