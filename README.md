# Task-Management
A Task Management API for tracking team work. Supports CRUD, searching, filtering (status/priority/assignee), assignment, and priority updates.


# Task Management API (ASP.NET Core Web API)

A simple Task Management API for tracking team work. Supports CRUD, searching, filtering (status/priority/assignee), assignment, and priority updates.

## Tech Stack
- ASP.NET Core Web API
- EF Core InMemory provider (no external database)
- Swagger / OpenAPI (for interactive API testing)

---

## How to Run Locally

### Prerequisites
- .NET SDK (8+ recommended)

### Run
From the solution root:

```bash
dotnet restore
dotnet run --project src/TaskManagement.Api
