# Library Management API

A **.NET API** for managing libraries with features for books, employees, attendance, customers, borrowing, and purchasing.  
Built with **Clean Architecture**, **JWT authentication**, **Unit of Work**, and **Specifications**, following professional API design patterns.

## Features

- Manage **Books**, **Employees**, **Customers**, and **Attendance**
- Handle **Borrowing** and **Purchasing** processes
- **JWT authentication** and role-based authorization
- Clean Architecture layers: `API`, `Application`, `Domain`, `Infrastructure`, `Persistence`
- **Unit Testing** included (`API.Test`)
- **Error handling**, middlewares, and action filters for robust API
- SQL Server backend with migration-ready `.bak` file

## Technologies

- .NET 6 / .NET Core
- SQL Server
- JWT Authentication
- Clean Architecture
- Unit Testing (xUnit / MSTest)
- Repository & Unit of Work patterns
- Specification pattern

## Setup

1. Clone the repository
2. Restore the solution and packages:
   - dotnet restore LibraryApp.sln
3. Restore SQL Server database using Database.bak.
4. Update appsettings.json with your SQL Server connection string:
```
"ConnectionStrings": {
  "DefaultConnection": "Server=.;Database=LibraryDB;Trusted_Connection=True;"
}
```
5. Run the API:
```
dotnet run --project API
```
7. Run tests:
```
dotnet test API.Test
```

## License

This project is licensed under the MIT License – see LICENSE.md
