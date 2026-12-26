# Dating App · Authentication API

**ASP.NET Core 2.2 · Entity Framework Core · SQL Server**

An early web API project exploring account registration and sign-in. The authentication flow is a useful starting point for reading the code.

1. [Startup](DatingApp.API/Startup.cs) configures MVC, authentication and database access.
2. [AuthController](DatingApp.API/Controllers/AuthController.cs) handles incoming account requests.
3. [AuthRepository](DatingApp.API/Data/AuthRepository.cs) contains the data access logic behind those requests.

## Historical environment

The [API project](DatingApp.API/DatingApp.API.csproj) targets `netcoreapp2.2`. Use an isolated development environment and a local test database if you need to reproduce the original setup. Review authentication and configuration before considering deployment.
