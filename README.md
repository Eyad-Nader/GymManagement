# 🏋️ Gym Management System

A full-featured **Gym Management System** built with **ASP.NET Core 8.0 MVC** following a clean **3-Layer Architecture** (Presentation, Business Logic, and Data Access Layers). It provides role-based access control, member & trainer management, subscription plans, session scheduling, booking & attendance tracking, and a real-time analytics dashboard.

![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![ASP.NET Core MVC](https://img.shields.io/badge/ASP.NET%20Core-MVC-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![EF Core](https://img.shields.io/badge/Entity%20Framework%20Core-8.0-512BD4?style=for-the-badge)
![SQL Server](https://img.shields.io/badge/SQL%20Server-Database-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)

---

## 📋 Table of Contents

- [Features](#-features)
- [Architecture & Design Patterns](#-architecture--design-patterns)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation & Setup](#installation--setup)
- [Default Seeded Accounts](#-default-seeded-accounts)
- [Contributing](#-contributing)

---

## ✨ Features

- **📊 Analytics Dashboard (`HomeController`)**
  - Overview of **Total Members**, **Active Members**, **Total Trainers**, and **Sessions** breakdown (**Upcoming**, **Ongoing**, **Completed**).
- **🔐 Authentication & Role-Based Authorization (`AccountController`)**
  - Cookie-based authentication powered by **ASP.NET Core Identity**.
  - Role-based access control with `SuperAdmin` and `Admin` roles (`Members` and `Bookings` management restricted to `SuperAdmin`).
- **👥 Members Management (`MembersController`)**
  - Full CRUD operations for gym members, including profile photo upload/serving (`IAttachmentService`) and dedicated **Health Record** details.
- **🧑‍🏫 Trainers Management (`TrainersController`)**
  - Create, view, update, and remove trainers.
- **💳 Plans & Memberships (`PlansController`, `MemberShipsController`)**
  - Manage workout/subscription plans (with automatic JSON seeding) and member subscriptions.
- **📅 Sessions & Bookings (`SessionsController`, `BookingsController`)**
  - Schedule training sessions, book members into sessions, view attendees for upcoming/ongoing sessions, mark attendance, and cancel bookings.
- **⚙️ Automatic Migrations & Data Seeding**
  - Pending Entity Framework Core migrations, initial plans (`wwwroot/Files/Plans.json`), and default Identity roles/users are automatically applied on startup via `ProgramExtensions.MigrationsAndSeedFilesAsync()`.

---

## 🏗️ Architecture & Design Patterns

The solution is organized into three decoupled layers:

```text
GymManagement.sln
├── GymManagement          # Presentation Layer (ASP.NET Core MVC, Controllers, Views, wwwroot)
├── GymManagement.BLL      # Business Logic Layer (Services, ViewModels, AutoMapper, Result Pattern)
└── GymManagement.Dal      # Data Access Layer (EF Core DbContext, Models, Repositories, Unit of Work)
```

### Patterns Used
- **3-Layer Architecture** (PL → BLL → DAL)
- **Repository & Unit of Work Pattern** (`IGenaricRepository<T>`, specialized repositories for `Bookings`, `MemberShips`, `Sessions`, and `IUnitOfWork`)
- **Result Pattern** (`Result` & `ResultKind`) for clean service-to-controller response handling
- **Dependency Injection** & **AutoMapper** (`MappingProfile`) for object-to-object mapping

---

## 🛠️ Tech Stack

| Category | Technology |
| :--- | :--- |
| **Framework** | ASP.NET Core 8.0 MVC |
| **Language** | C# (.NET 8.0) |
| **ORM** | Entity Framework Core 8.0.28 |
| **Database** | Microsoft SQL Server |
| **Authentication** | ASP.NET Core Identity (`Microsoft.AspNetCore.Identity.EntityFrameworkCore`) |
| **Object Mapping** | AutoMapper 16.2.0 |
| **Frontend** | Razor Views, HTML5, CSS3, Bootstrap, JavaScript |

---

## 📂 Project Structure

```text
GymManagement/
├── GymManagement/                  # Presentation Layer (GymManagement.pl.csproj)
│   ├── Controllers/                # Account, Bookings, Home, Members, MemberShips, Plans, Sessions, Trainers
│   ├── Views/                      # Razor Views & Shared Layouts
│   ├── wwwroot/                    # Static assets & seeded JSON files (Files/Plans.json)
│   ├── Program.cs                  # DI registration & HTTP request pipeline
│   └── ProgramExtensions.cs        # Startup migrations & data seeding extension
├── GymManagement.BLL/              # Business Logic Layer (GymManagement.BLL.csproj)
│   ├── Attachment/                 # File upload/attachment service
│   ├── Common/                     # Result & ResultKind helpers
│   ├── Services/                   # Service interfaces & implementations
│   ├── ViewModels/                 # Feature-organized ViewModels
│   └── MappingProfile.cs           # AutoMapper profiles
└── GymManagement.Dal/              # Data Access Layer (GymManagement.DAL.csproj)
    ├── Data/
    │   ├── Configurations/         # EF Core Fluent API entity configurations
    │   ├── DataSeeding/            # GymDataSeeding & IdentityDataSeeding
    │   ├── DbContexts/             # GymDbContext
    │   ├── Migrations/             # EF Core migrations
    │   └── Models/                 # Domain entities & enums
    └── Repositories/               # Generic & entity-specific repositories + UnitOfWork
```

---

## 🚀 Getting Started

### Prerequisites

- [.NET 8.0 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [SQL Server](https://www.microsoft.com/en-us/sql-server/sql-server-downloads) (or SQL Server Express / LocalDB)
- Visual Studio 2022, VS Code, or JetBrains Rider

### Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/GymManagement.git
   cd GymManagement
   ```

2. **Configure the Database Connection String**

   Update `ConnectionStrings:DefaultConnection` in `GymManagement/appsettings.Development.json` (or `GymManagement/appsettings.json`) to point to your local SQL Server instance:
   ```json
   {
     "ConnectionStrings": {
       "DefaultConnection": "Server=.;Database=GymDb;Trusted_Connection=True;MultipleActiveResultSets=true;TrustServerCertificate=True"
     }
   }
   ```

3. **Restore dependencies & run the application**
   ```bash
   dotnet restore
   dotnet run --project GymManagement/GymManagement.pl.csproj
   ```
   > **Note:** On startup, the application automatically applies any pending EF Core migrations and seeds the default plans, roles, and admin users.

4. **Open in browser**

   Navigate to the URL shown in the terminal (e.g., `https://localhost:xxxx` or `http://localhost:xxxx`). You will be directed to `/Account/Login`.

---

## 🔑 Default Seeded Accounts

The application seeds two roles (`SuperAdmin` and `Admin`) with default credentials in `IdentityDataSeeding.cs` for local testing:

| Role | Email | Password |
| :--- | :--- | :--- |
| **SuperAdmin** | `eyadnader322@gmail.com` | `SAdmin@123` |
| **Admin** | `Admin@gmail.com` | `Admin@123` |

> ⚠️ **Security Note:** Change or remove default seeded credentials before deploying to a production environment.

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to fork the repository and submit a pull request.
