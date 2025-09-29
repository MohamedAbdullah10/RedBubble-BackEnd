# RedBubble Backend (ASP.NET Core)

Layered .NET backend for a Redbubble‑style store.

- Clean Architecture: Domain, Application, Infrastructure, WebAPI
- EF Core data access, migrations, and seeding
- JWT auth with refresh tokens
- Payments, Orders, Catalog, Users
- Optional admin dashboard (Razor) for management

## Solution Structure
RedBubble.sln
├─ RedBubble.Domain/ # Entities, value objects, enums, domain interfaces
├─ RedBubble.Application/ # DTOs, business services, mapping profiles
├─ RedBubble.Infrastructure/ # EF Core, repositories, DI, DataSeed, migrations
├─ RedBubble.WebAPI/ # ASP.NET Core API project (controllers, program)
└─ RedBubble.Dashboard/ # (Optional) Admin dashboard (Razor)

## Requirements

- .NET SDK 8.x
- SQL Server (or adjust connection string/provider)
- EF Core Tools (optional, for migrations):  
  `dotnet tool install --global dotnet-ef`

## Quick Start

1) Restore and build
```bash
dotnet restore
dotnet build
```

2) Configure connection string  
Edit `RedBubble.WebAPI/appsettings.Development.json`:
```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=.;Database=RedBubble;Trusted_Connection=True;TrustServerCertificate=True;"
  },
  "Jwt": {
    "Key": "<your-strong-secret>",
    "Issuer": "RedBubble",
    "Audience": "RedBubbleClient",
    "ExpiryMinutes": 60,
    "RefreshExpiryDays": 7
  }
}
```

3) Apply database migrations
```bash
cd RedBubble.Infrastructure
dotnet ef database update --startup-project ../RedBubble.WebAPI
```

4) Run the API
```bash
cd ../RedBubble.WebAPI
dotnet run
```
- HTTPS: https://localhost:7106  
- HTTP: http://localhost:5186 (if enabled)

Trust dev cert if needed:
```bash
dotnet dev-certs https --trust
```

## Data Seeding

- Seeding logic lives in `RedBubble.Infrastructure/DataAccess/DataSeed.cs`.
- If not called on startup, run a small bootstrap in `Program.cs` to seed at app start:
```csharp
// using var scope = app.Services.CreateScope();
// await DataSeed.SeedAsync(scope.ServiceProvider);
```
- Alternatively, run a one‑off console/hosted task to invoke `DataSeed`.

## Projects Overview

- RedBubble.Domain
  - Entities and enums (e.g., ProductVariant, Order, Category, Design, Color, Size)
  - Domain interfaces

- RedBubble.Application
  - DTOs for Identity, Orders, Products, etc.
  - Services: `AccountService`, `OrderService`, `PaymentService`, `UserService`, `Products/*`
  - Mapping profiles (AutoMapper style)

- RedBubble.Infrastructure
  - EF Core DbContext, repositories, and implementations
  - `DependencyInjection.cs` to register Infrastructure services
  - `Migrations/` and `DataSeed.cs`

- RedBubble.WebAPI
  - Controllers (Account, Products, Orders, Payment, Category, Size, Color, etc.)
  - Auth/JWT, middleware, DI setup
  - `appsettings*.json` for environment configuration

- RedBubble.Dashboard (Optional)
  - Admin Razor views for management workflows

## API Highlights

- Auth: `POST /api/Account/register`, `POST /api/Account/login`, `POST /api/Account/refresh-token`
- Catalog: `GET /api/ProductVariant` (filters: page, pageSize, searchItem, Category, sortColumn=price, sortOrder=asc|desc)
- Category: `GET /api/Category`
- Orders: `GET/POST /api/Order`
- Payment: endpoints under `/api/Payment`

Swagger (if enabled) will list all endpoints.

## CORS

Allow the frontend origin (e.g., http://localhost:4200):
```csharp
builder.Services.AddCors(o => {
  o.AddPolicy("dev", p => p
    .WithOrigins("http://localhost:4200")
    .AllowAnyHeader()
    .AllowAnyMethod()
    .AllowCredentials());
});
app.UseCors("dev");
```

## Migrations

Create new migration:
```bash
cd RedBubble.Infrastructure
dotnet ef migrations add <Name> --startup-project ../RedBubble.WebAPI
dotnet ef database update --startup-project ../RedBubble.WebAPI
```

## Troubleshooting

- Invalid credentials return 400/401:
  - Frontend shows a friendly message; ensure API returns proper status codes.

- HTTPS / Certificate errors:
  - Run `dotnet dev-certs https --trust`.

- CORS blocked:
  - Add the frontend origin in CORS policy and `UseCors`.

- Connection string:
  - Ensure `DefaultConnection` matches your SQL Server and that the DB is reachable.

## Scripts (examples)

- Run API:
```bash
cd RedBubble.WebAPI
dotnet run
```

- Publish API:
```bash
cd RedBubble.WebAPI
dotnet publish -c Release -o ./publish
```

## License

For educational purposes.
