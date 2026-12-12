# CS.312 Modern Development Tools — Team 40
## Library Management System

A Windows Forms desktop application with a SQL Server database and a multithreaded TCP server.

- **pro1** — the library client: dashboard, books, members, borrow, return, reports, and a TCP client page.
- **LibraryServer** — a multithreaded TCP server that answers availability requests and broadcasts notices.

---

## Requirements

| | |
|---|---|
| OS | Windows 10 / 11 |
| SDK | **.NET 10 SDK** (both projects target `net10.0-windows`) |
| Database | SQL Server **LocalDB** (installed with Visual Studio) or any SQL Server instance |
| IDE (optional) | Visual Studio 2022 17.13 or newer (the solution is `pro1.slnx`) |

---

## Setup

**1. Create the database.**
Open `Database/Scripts/01_CreateLibraryDB.sql` in SQL Server Management Studio (or Azure Data Studio) and run it.
It creates the `LibraryDB` database, all tables, keys, indexes, and inserts the sample rows.

**2. Point the app at your SQL instance (only if needed).**
The connection string lives in exactly one place, `pro1/DatabaseConfig.cs`:

```
Server=(localdb)\MSSQLLocalDB;Database=LibraryDB;Integrated Security=True;TrustServerCertificate=True;
```

If your instance is not `(localdb)\MSSQLLocalDB`, change that line.

**3. Build.**

```
dotnet build pro1.slnx
```

---

## Run

Start the server first, then the client.

```
dotnet run --project LibraryServer
```

In the server window: bind address `127.0.0.1`, port `5000`, press **Start**.

```
dotnet run --project pro1
```

In the client, open the **Network** page, use `127.0.0.1` and port `5000`, press **Connect**, then **Get availability**.

---

## Self-test

The client ships with an automated test mode that exercises the whole stack:

```
dotnet run --project pro1 -- --test
```

It runs nine checks — database connection, initialization of all 7 forms, dashboard queries, GDI+ chart rendering, book and member CRUD, the `MemberAdded` event, borrow/return SQL transactions including rollback, the async report query, and the Lab 11 parallel report processing with cancellation — and prints `ALL_COMPREHENSIVE_TESTS_PASSED` when everything works.

---

## Project layout

```
pro1.slnx                     solution (client + server)
Database/Scripts/             SQL creation + seed script
pro1/                         Windows Forms client
  LibraryDatabase.cs          the single data-access layer
  DatabaseConfig.cs           the single connection string
  DashboardForm.cs            summary tiles + availability doughnut chart
  BooksForm.cs                book CRUD + search + category filter
  MembersForm.cs              member CRUD
  BorrowForm.cs               issue a loan (SQL transaction)
  ReturnForm.cs               return a loan (SQL transaction)
  ReportsForm.cs              async report query, parallel processing, CSV export
  NetworkForm.cs              TCP client page
  SidebarControl.cs           shared navigation control
LibraryServer/                multithreaded TCP server
```
