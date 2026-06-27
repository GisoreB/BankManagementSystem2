# Bank Management System

ASP.NET Core Web API for managing branches, bank accounts, and users (customers, employees, managers) with role-based access control and permission mappings.

---

## 🛠️ Tech Stack

- **C# / .NET 10**
- **ASP.NET Core Web API**
- **Entity Framework Core** + SQL Server
- **JWT Authentication**
- **FluentValidation**
- **BCrypt** (password hashing)

---

## 📌 Overview

BankManagementSystem is a backend REST API built around a banking domain model. It provides CRUD operations for core entities and dedicated endpoints for many-to-many relationships such as customer↔account access, employee↔branch assignments, and employee↔account permissions.

Key architectural decisions:
- Dependency Injection throughout — no manual `new DbContext()` or `new Service()`
- Generic `BaseCrudController<TEntity, ...>` and `BaseService<T>` eliminate boilerplate across all resources
- Passwords hashed with BCrypt — never stored as plain text
- Configuration-driven — connection string and JWT secret live in `appsettings.json`, not in source code

---

## ✨ Features

**Authentication & Authorization**
- JWT token-based authentication via `POST /api/auth/login`
- Role-based authorization: `Manager`, `Employee`, `Customer`
- Registration endpoint for new customers
- Role promotion/demotion by Manager (`POST /api/auth/set-role`)

**CRUD Resources**
- `Branches` — Manager only
- `Accounts` — Employee/Manager; Employee access gated by per-account permissions
- `Customers` — Customers see only their own profile; management by Employee/Manager
- `Employees` — Employees see only their own profile; management by Manager
- `Managers` — Manager only

**Junction Resources (composite keys)**
- `CustomerAccounts` — customer access to account with role: `PRIMARY` / `JOINT`
- `EmployeeBranches` — employee assignment to branch with position and start date
- `ManagerBranches` — manager assignment to branch
- `EmployeeAccountPermissions` — per-account permissions for employees: `READ` / `WRITE`

**Search Endpoints**
Every resource exposes `POST /api/<resource>/get` with:
- `Filter` — resource-specific fields (IBAN, date ranges, balance range, etc.)
- `Pager` — `Page`, `PageSize`
- `OrderBy` + `SortAsc`

---

## 🔐 Access Rules

| Role | Access |
|------|--------|
| Manager | Full access to all resources, role management, permission management |
| Employee | Manage accounts (READ permission required for GET, WRITE for PUT/DELETE); own profile only |
| Customer | Own profile only; own CustomerAccounts only |

Default seeded Manager account:
- Email: `stivanp3@gmail.com`
- Password: `admin123`

---

## ▶️ How to Run

**Prerequisites:** .NET 10 SDK, SQL Server (local or Express)

1. Clone the repository
2. Set your connection string in `API/appsettings.Development.json`:
```json
{
  "ConnectionStrings": {
    "Default": "Server=YOUR_SERVER;Database=BankDb;Integrated Security=True;Encrypt=True;TrustServerCertificate=True;"
  },
  "Jwt": {
    "Key": "your-secret-key-min-32-chars",
    "Issuer": "BankAPI",
    "Audience": "BankClients",
    "ExpiresMinutes": 60
  }
}
```
3. Apply migrations:
```bash
dotnet tool install --global dotnet-ef
dotnet ef database update --project Common --startup-project API
```
4. Run the API:
```bash
dotnet run --project API
```
5. Open Swagger at `https://localhost:{port}/swagger`, authenticate via `POST /api/auth/login`, and use the returned `Bearer <token>` for protected endpoints.

---

## 📁 Project Structure
```
BankManagementSystem/
├── API/
│   ├── Controllers/
│   └── DTOs/
│       ├── RequestDTOs/
│       └── ResponseDTOs/
│   ├── Services/
├── Common/
│   ├── Entities/
│   ├── Persistence/
│   ├── Services/
│   └── Migrations/
└── README.md
```
---

## 👤 Screenshots
<img width="1914" height="952" alt="Screenshot 2026-06-27 082638" src="https://github.com/user-attachments/assets/76e07608-ba9b-4c95-8350-f423a3285cb6" />
<img width="1919" height="975" alt="Screenshot 2026-06-27 082748" src="https://github.com/user-attachments/assets/711f1dc0-ec4b-42b9-baa6-819ae77005d2" />
<img width="1919" height="972" alt="Screenshot 2026-06-27 082805" src="https://github.com/user-attachments/assets/1442912c-e0cb-4f8a-9415-8ef4602904cd" />
<img width="1917" height="968" alt="Screenshot 2026-06-27 083154" src="https://github.com/user-attachments/assets/e2b9db23-7cbb-4cf7-8320-1a4ea6ed56e2" />
<img width="1920" height="1080" alt="Screenshot 2026-06-27 085015" src="https://github.com/user-attachments/assets/3c574fec-cb9e-46e2-ad3f-d3fbf920f277" />
<img width="1920" height="1080" alt="Screenshot 2026-06-27 085527" src="https://github.com/user-attachments/assets/1094acfd-b821-4e14-a78a-e24c57eb0cba" />
<img width="1920" height="1080" alt="Screenshot 2026-06-27 100523" src="https://github.com/user-attachments/assets/542f2db9-cde9-4686-aaa7-7035d6c569fb" />
<img width="1919" height="829" alt="Screenshot 2026-06-27 082619" src="https://github.com/user-attachments/assets/5168016b-3a23-43e0-8eb8-64e0ec405ed4" />
