# AngularProject Web API

AngularProject is an ASP.NET Core Web API for an e-commerce application. It exposes product, category, registration, and login endpoints backed by SQL Server, Entity Framework Core, and ASP.NET Core Identity. This repository contains the backend only; it does not contain the Angular client.

## Technology

- .NET 8 (`net8.0`)
- ASP.NET Core controllers and Swagger/OpenAPI
- Entity Framework Core 8 with SQL Server
- ASP.NET Core Identity for user and role storage
- JWT bearer authentication for protected product-management endpoints

## Repository layout

```text
AngularProject.sln
AngularProject/
  Configurations/  JWT configuration model
  Controllers/     Product, category, and authentication endpoints
  DTO/             Product and authentication request/response types
  Migrations/      Entity Framework Core database migrations
  Models/          Product, category, and Identity database context
  Repository/      Generic Entity Framework repository
  UnitOfWork/      Product/category repositories and save operations
  Program.cs       Dependency injection, middleware, auth, CORS, and role setup
  appsettings*.json
```

## Requirements

- .NET 8 SDK
- A SQL Server instance that the application can reach
- The .NET Entity Framework Core CLI (`dotnet-ef`) if you need to apply migrations

## Configure the database and JWT key

The application reads `ConnectionStrings:DefaultConnection` and `JwtConfig:Secret` from configuration. The committed `appsettings.json` currently contains credential values: replace and rotate them, and do not use those values in a shared or production environment.

For local development, store overrides with .NET User Secrets from the repository root:

```powershell
dotnet user-secrets init --project .\AngularProject\AngularProject.csproj
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "<your SQL Server connection string>" --project .\AngularProject\AngularProject.csproj
dotnet user-secrets set "JwtConfig:Secret" "<a long, random signing key>" --project .\AngularProject\AngularProject.csproj
```

Alternatively, supply environment variables using the double-underscore configuration separator:

```text
ConnectionStrings__DefaultConnection
JwtConfig__Secret
```

The app's CORS policy currently permits the Angular development origin `http://localhost:4200` and allows any method and header from that origin. Update the policy in `Program.cs` if the client runs at another origin.

## Create or update the database

Migrations are included under `AngularProject/Migrations`. The application does not apply migrations automatically at startup. Install the EF Core CLI tool if it is not already available, then apply the migrations:

```powershell
dotnet tool install --global dotnet-ef --version 8.0.4
dotnet ef database update --project .\AngularProject\AngularProject.csproj
```

The database context includes the `Products` and `Categories` tables as well as ASP.NET Identity tables. Products have a category relationship.

## Run and build

From the repository root:

```powershell
dotnet restore .\AngularProject.sln
dotnet build .\AngularProject.sln
dotnet run --project .\AngularProject\AngularProject.csproj
```

The supplied Development launch profiles use `http://localhost:5204` and `https://localhost:7176`. Swagger UI is available at `/swagger` when the app runs in the Development environment. Swagger is not enabled by the current pipeline outside Development.

No test project is included in the solution at this time.

## API reference

Routes use the controller names in `api/[controller]`; the examples below use the casing in the source. Product list endpoints accept `pageNumber` (default `1`) and `pageSize` (default `4`). The all-products endpoint returns an object containing `TotalCount`, `PageSize`, `PageNumber`, and `Items`. Each product item contains `Id`, `Name`, `Price`, `Description`, `ImageUrl`, `CategoryId`, `CategoryName`, `Brand`, `Stock`, and `ModelYear`.

| Method | Route | Access | Purpose |
| --- | --- | --- | --- |
| `GET` | `/api/Product?pageNumber=1&pageSize=4` | Public | List products with pagination |
| `GET` | `/api/Product/{id}` | Public | Get a product by ID |
| `GET` | `/api/Product/getbycategory/{id}?pageNumber=1&pageSize=4` | Public | List products for a category |
| `POST` | `/api/Product` | Admin JWT | Create a product |
| `PUT` | `/api/Product/{id}` | Admin JWT | Update a product; the route ID must match the DTO ID |
| `DELETE` | `/api/Product/{id}` | Admin JWT | Delete a product |
| `GET` | `/api/Category` | Public | List categories |
| `GET` | `/api/Category/{id}` | Public | Get a category by ID |
| `POST` | `/api/Category` | No authorization attribute | Create a category |
| `PUT` | `/api/Category/{id}` | No authorization attribute | Update a category |
| `DELETE` | `/api/Category/{id}` | No authorization attribute | Delete a category |
| `POST` | `/api/AuthManagement/Register` | Public | Register and receive a JWT |
| `POST` | `/api/AuthManagement/Login` | Public | Authenticate and receive a JWT |

Registration accepts `Name`, `Email`, and `Password`. Login accepts `Email` and `Password`. Successful authentication responses include `Result` and `Token`; the login response also includes `UserName`. Include the token in the `Authorization: Bearer <token>` header when calling the product write endpoints.

## Authentication and operational notes

- The application creates the `Admin` and `User` roles if they do not already exist. New registrations normally receive the `User` role; the registration controller also contains an email-based Admin assignment that should be reviewed and removed or replaced before deployment.
- Only product create, update, and delete actions are marked as requiring the Admin role. Category write actions currently have no authorization attribute.
- Tokens are issued with a six-hour expiration, but the JWT bearer validation configuration currently disables lifetime and expiration validation. Do not rely on token expiration for access control until that configuration is corrected.
- Product category filtering currently happens after repository pagination. As a result, category-filtered page contents and totals may not represent the full set of products in that category.
- The project is configured for a local Angular development origin; configure CORS deliberately for any other client origin.
