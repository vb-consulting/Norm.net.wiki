# Norm Micro-ORM Manual

## Table of Contents

## Getting Started

### Install the package into your project:

```txt
> dotnet add package Norm.net
```

The package is lightweight and it doesn't have any additional dependencies.

### Add using Norm directive in a file where you want to use extensions:

```csharp
using Norm;
```

### 1) Initialize your database connection as you normally do, nothing special in this step. 

Connection object is object derived from `System.Data.Common.DbConnection` base class. 

For example, that includes `SqlConnection` for SQL Server, `NpgsqlConnection` for PostgreSQL, `SQLiteConnection` for SQLite, `MySqlConnection` for MySQL, and so on. All known SQL database providers derive their connection objects from `System.Data.Common.DbConnection` base class. 

Connection object can be created and disposed on spot or injected, the same way as you normally do, no changes required here.

### 2) Start using connection object extensions:

- `Execute` - executes SQL command.
- `Single` - executes SQL command and returns value or values from a single row. 
- `Read` - executes SQL command and generates an iterator for returned tuples.
- `Query` - executes SQL command and generates an iterator for values mapped to instances (`class` or `record`)

## Executing SQL commands with the `Execute` extension

`Execute` will execute SQL command and return the same connection instance.

Signature:

```csharp
public static DbConnection Execute(this DbConnection connection, string command);
```

Example:

```csharp
connection.Execute("Your SQL Command here");
```

Returned connection instance can be used for chaining of multiple calls. For example:

```csharp
connection
    .Execute("Your SQL Command 1")
    .Execute("Your SQL Command 2")
    .Execute("Your SQL Command 3");
```

## Read single results from the database with the `Single` extension

`Single` will execute SQL command and return tuples from a single row.

Signatures:

```csharp
public static (string name, object value)[] Single(this DbConnection connection, string command);
public static T Single<T>(this DbConnection connection, string command);
public static (T1, T2) Single<T1, T2>(this DbConnection connection, string command);
public static (T1, T2, T3) Single<T1, T2, T3>(this DbConnection connection, string command);
public static (T1, T2, T3, T4) Single<T1, T2, T3, T4>(this DbConnection connection, string command);
//
//... overload versions up to a maximum of 12 tuples:
//
```

### Non-generic version:

```csharp
public static (string name, object value)[] Single(this DbConnection connection, string command);
```

Returns array of field values, where each field value is represented as a tuple of `string name` and `object value`.

Example:

```csharp
var values = connection.Single("select value from table");
var (name, value) = values[0];
```

Important notes:

> If the SQL query doesn't return any result, the array will be zero length.
> All database nulls are automatically converted to `null` where applicable.

### Generic versions:

Signatures:

```csharp
public static T Single<T>(this DbConnection connection, string command);
public static (T1, T2) Single<T1, T2>(this DbConnection connection, string command);
public static (T1, T2, T3) Single<T1, T2, T3>(this DbConnection connection, string command);
public static (T1, T2, T3, T4) Single<T1, T2, T3, T4>(this DbConnection connection, string command);
//
//... overload versions up to a maximum of 12 tuples:
//
```

Return a single value or a tuple with the type defined by generic parameters.

Read a single `int` value example:

```csharp
var id = connection.Single<int>("select id from table");
```

Read a single `int` and `string` values example:

```csharp
var (id, name) = connection.Single<int, string>("select id, name from table");
```

Read a single three-values example:

```csharp
var (id, name, birth) = connection.Single<int, string, DateTime>("select id, name, birth from table");
```

Important notes:

> If the SQL query doesn't return any result, values will have a `default` value.
> All database nulls are automatically converted to `null` where applicable.
