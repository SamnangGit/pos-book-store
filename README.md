# BookStore POS System

A comprehensive Point of Sale (POS) application for bookstore management built with WPF and Entity Framework.

## Overview

This is a Windows desktop application designed to manage all aspects of a bookstore business, including inventory management, sales processing, customer tracking, and reporting. The application uses a database-first approach with Entity Framework 6 to interact with a SQL Server database.

## Features

### Core Modules

- **Sales Management**
  - Process book sales through an intuitive POS interface
  - Track sales history and records
  - Generate sales reports
  - Flash sale support

- **Inventory Management**
  - Book catalog management
  - Stock level tracking
  - Author and publisher information
  - Category organization

- **Purchase Management**
  - Purchase order creation and tracking
  - Supplier management
  - Purchase detail records and reports

- **Customer Management**
  - Customer information tracking
  - Customer purchase history

- **Employee Management**
  - Employee records
  - User authentication and login system

- **Reporting**
  - Sales reports
  - Purchase reports
  - Stock reports

## Technology Stack

- **Framework**: .NET Framework 4.8
- **UI Framework**: WPF (Windows Presentation Foundation)
- **Database**: SQL Server
- **ORM**: Entity Framework 6.2.0
- **Development Approach**: Database First

## Prerequisites

Before running this application, ensure you have the following installed:

- Windows OS (Windows 7 or later)
- .NET Framework 4.8 or later
- SQL Server (2016 or later recommended)
- Visual Studio 2015 or later (for development)

## Database Setup

### Option 1: Using the Database Backup

1. Locate the `BookstoreDB.bak` file in the project root
2. Open SQL Server Management Studio (SSMS)
3. Right-click on "Databases" and select "Restore Database"
4. Choose "Device" and browse to the `BookstoreDB.bak` file
5. Click OK to restore the database

### Option 2: Using the SQL Script

1. Open SQL Server Management Studio (SSMS)
2. Open the `script.sql` file from the project root
3. Execute the script to create the database and tables

## Configuration

After setting up the database, update the connection string in `App.config`:

```xml
<connectionStrings>
  <add name="BookstoreDBEntities"
       connectionString="metadata=res://*/POSModel.csdl|res://*/POSModel.ssdl|res://*/POSModel.msl;
                        provider=System.Data.SqlClient;
                        provider connection string=&quot;
                        data source=YOUR_SERVER_NAME;
                        initial catalog=BookstoreDB;
                        integrated security=True;
                        MultipleActiveResultSets=True;
                        App=EntityFramework&quot;"
       providerName="System.Data.EntityClient" />
</connectionStrings>
```

Replace `YOUR_SERVER_NAME` with your SQL Server instance name.

## Installation & Running

1. Clone the repository:
   ```bash
   git clone https://github.com/SamnangGit/pos-book-store.git
   ```

2. Open the solution file `BookStoreDBFirst.sln` in Visual Studio

3. Restore NuGet packages:
   - Right-click on the solution in Solution Explorer
   - Select "Restore NuGet Packages"

4. Build the solution:
   - Press `Ctrl+Shift+B` or select Build > Build Solution

5. Run the application:
   - Press `F5` or select Debug > Start Debugging

## Project Structure

```
BookStoreDBFirst/
├── Models/                 # Entity Framework models (auto-generated)
│   ├── Author.cs
│   ├── Book.cs
│   ├── Category.cs
│   ├── Customer.cs
│   ├── Employee.cs
│   ├── Publisher.cs
│   ├── Sale.cs
│   ├── Purchase_order.cs
│   └── ...
├── Windows/               # XAML windows and their code-behind
│   ├── LoginWindow.xaml
│   ├── MainWindow.xaml
│   ├── POSSellWindow.xaml
│   ├── BookOPWindow.xaml
│   ├── CustomerOPWindow.xaml
│   └── ...
├── POSModel.edmx         # Entity Framework model
├── App.config            # Application configuration
└── App.xaml              # Application definition
```

## Key Components

### Windows/Forms

- **LoginWindow**: User authentication
- **MainWindow**: Main application dashboard
- **POSSellWindow**: Sales processing interface
- **BookOPWindow**: Book operations (Add/Edit)
- **BookViewWindow**: View books
- **AuthorOPWindow**: Author operations
- **CustomerOPWindow**: Customer operations
- **EmployeeOPWindow**: Employee operations
- **PublisherOPWindow**: Publisher operations
- **SaleViewWindow**: View sales
- **SaleRecordViewWindow**: Sales records
- **PurchaseReportViewWindow**: Purchase reports

### Database Entities

- Author
- Book
- Category
- Customer
- Employee
- Publisher
- Sale & Sale_detail
- Purchase_order & Purchase_detail
- Stock
- Supplier
- Flash_sale

## Development Status

This project is currently in development and not yet fully completed. Some features may be in progress or subject to change.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is open source and available under the [MIT License](LICENSE).

## Support

For issues, questions, or contributions, please open an issue on the GitHub repository.

## Screenshots

<!-- Add screenshots of your application here -->

## Acknowledgments

- Built with Entity Framework
- UI designed with WPF
- Database: SQL Server
