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