# StudyRooms API

![Status](https://img.shields.io/badge/status-under%20construction-orange)

A REST API for booking study rooms, built with ASP.NET Core and PostgreSQL.

## The problem

Study rooms are often booked with a shared spreadsheet or a sheet of paper on the door, which leads to double bookings and rooms held by people who never show up. The goal of StudyRooms API is to let students book rooms in 30-minute slots, guarantee that the same room can never be booked twice for the same time, and free a room automatically when nobody checks in.

## Planned stack

| Area | Technology |
| --- | --- |
| Language and framework | C# and ASP.NET Core (.NET 10 LTS) |
| Database | PostgreSQL with Entity Framework Core |
| Caching | HybridCache with Redis |
| Testing | xUnit, Testcontainers, k6 |
| Containers | Docker and Docker Compose |
| CI/CD | GitHub Actions |
| Hosting | Render (API) and Neon (PostgreSQL) |
| Observability | OpenTelemetry |

## Status

This project is under construction and is being built in public, one stage at a time.

- [ ] Environment and repository setup
- [ ] Requirements, domain model and API skeleton
- [ ] Rooms CRUD with EF Core
- [ ] Bookings and business rules
- [ ] Automated tests and CI
- [ ] Authentication and authorization
- [ ] Concurrency: preventing overlapping bookings
- [ ] Performance: pagination, indexes, caching and rate limiting
- [ ] Background jobs and notifications
- [ ] Observability
- [ ] Docker and cloud deployment
- [ ] Final polish

## How to run

### Prerequisites

- .NET 10 SDK
- Docker

From the project root, create the `.env` file from the example.

PowerShell:

```powershell
Copy-Item .env.example .env
```

Bash:

```bash
cp .env.example .env
```

Start PostgreSQL with Docker Compose:

```bash
docker compose up -d
```

Restore the dependencies and build the solution:

```bash
dotnet restore
dotnet build
```

Run the API:

```bash
dotnet run --project ./src/StudyRooms.Api/StudyRooms.Api.csproj
```

The API will be available at `http://localhost:5256`. In development mode, the OpenAPI documentation is available at `/openapi/v1.json`, the Scalar interface at `/scalar/v1`, and the application health endpoint at `/health`.

## License

MIT — see [LICENSE](LICENSE).