# SecureAPI_JWT

ASP.NET Core 9 Web API secured with **JWT (JSON Web Tokens)**, **ASP.NET Core Identity**, **Entity Framework Core (SQL Server / LocalDB)**, and **Swagger** with Bearer authentication.

## Features
- User registration (`POST /api/Auth/register`) with default `User` role
- User login & JWT generation (`POST /api/Auth/token`)
- Role assignment (`POST /api/Auth/addrole`)
- Role-based authorization (`[Authorize(Roles = "admin")]` on `GET /WeatherForecast`)
- Swagger UI with JWT Bearer authorization support

## Getting Started
1. Update the connection string in `SecureAPI_JWT/appsettings.json` if needed.
2. Apply Entity Framework Core migrations:
   ```bash
   cd SecureAPI_JWT
   dotnet ef database update
   ```
3. Run the API:
   ```bash
   dotnet run
   ```
4. Open Swagger UI at `https://localhost:7168/swagger`.
