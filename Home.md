## Getting Started

1) ### Install the package into your project:

```txt
> dotnet add package Norm.net
```

The package is lightweight and it doesn't have any additional dependencies.

### Add using Norm directive in a file where you want to use extensions:

```csharp
using Norm;
```

### 2) Initialize your database connection as you normally do, nothing special in this step. 

Connection object is object derived from `System.Data.Common.DbConnection` base class. 

For example, that includes `SqlConnection` for SQL Server, `NpgsqlConnection` for PostgreSQL, `SQLiteConnection` for SQLite, `MySqlConnection` for MySQL, and so on. All known SQL database providers derive their connection objects from `System.Data.Common.DbConnection` base class. 

Connection object can be created and disposed on spot or injected, the same way as you normally do, no changes required here.

### 3) Start using connection object extensions:

- [`Execute`](https://github.com/vb-consulting/Norm.net/wiki/Executing-SQL-commands-with-the-Execute-extension) - executes SQL command.
- [`Single`](https://github.com/vb-consulting/Norm.net/wiki/Read-single-results-from-the-database-with-the-Single-extension) - executes SQL command and returns value or values from a single row. 
- `Read` - executes SQL command and generates an iterator for returned tuples.
- `Query` - executes SQL command and generates an iterator for values mapped to instances (`class` or `record`)

