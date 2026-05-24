# Faculty Management System (FMS)

A comprehensive .NET 8/10 based Faculty Management System built with Razor and jQuery.

## Technology Stack
- **Framework**: .NET 8/10
- **Frontend**: Razor, jQuery
- **Database**: SQL Server
- **Architecture**: MVC/MVVM with Repository Pattern

## Features

### Administrative Management
- Company Management
- Company Rights & Form Settings
- Branch Management
- User Management
- User Rights Management

### Academic Structure
- Class Management
- Subject Management
- Curriculum Management
- Admission Session Management
- COA (Chart of Accounts)

### Financial Management
- Discount Types
- Fee Types
- Fee Structure
- Allowance Types
- Deduction Types
- Loan Types
- Overtime Policies
- Opening Balance Management
- Discount Management
- Student Challan System
- Fee Receipts
- Bank Receipts

### Student Management
- Student Registration (Single & Bulk)
- Student Registration by Wizard
- Program Status Updates
- Student Ledger Management

### Examination System
- Subject Questioner Management
- Class Exam Setup & Paper Pattern
- Exam Generation
- Result Upload
- Result Gazettes
- Result Cards

## Project Structure
```
FMS/
├── FMS.Web/                 # Web Application (Razor Pages & MVC)
├── FMS.Core/                # Core Business Logic
├── FMS.Data/                # Data Access Layer
├── FMS.Models/              # Domain Models & DTOs
├── FMS.Services/            # Business Services
└── FMS.Infrastructure/      # Infrastructure Services
```

## Getting Started

1. Clone the repository
2. Update database connection string in appsettings.json
3. Run migrations: `dotnet ef database update`
4. Build and run: `dotnet run`

## Development

See individual module documentation in the respective folders.
