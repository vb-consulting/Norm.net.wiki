## Read the results from the database with the `Read` extension

`Read` will execute SQL command and build an enumerator that yields tuples from your command results.

Important:

> Actual execution will not start until the iteration by `foreach` is executed.

### Non-generic version:

Signature:

```csharp
public static IEnumerable<(string name, object value)[]> Read(this DbConnection connection, string command)
```

Returns `IEnumerable` enumerator that contains an array of field values, where each field value is represented as a tuple of `string name` and `object value`.

Build a list of values:

```csharp
using System.Linq;

//...

var list = connection.Read("select value from table").Select(t => t.value).ToList();
```

Expressions `Select(t => t.value)` creates a single value projection and `ToList()` triggers the actual execution and the enumeration and generates a list.

### Generic versions:

Signatures:

```csharp
public static IEnumerable<T> Read<T>(this DbConnection connection, string command);

public static IEnumerable<(T1, T2)> Read<T1, T2>(this DbConnection connection, string command);

public static IEnumerable<(T1, T2, T3)> Read<T1, T2, T3>(this DbConnection connection, string command);

//
//... overload versions up to a maximum of 12 tuples:
//
```

Iterate a single `int` value example:

```csharp
foreach(var id in connection.Read<int>("select id from table"))
{
    // do something with id ...
}
```

Iterate a two value tuples `int` and `string` example:

```csharp
foreach(var (id, name) in connection.Read<int, string>("select id, name from table"))
{
    // do something with id and name ...
}
```

Build a dictionary from `int` and `string` values example:

```csharp
using System.Linq;

//...
var dictionary = connection.Read<int, string>("select id, name from table").ToDictionary(t => t.Item1, t => t.Item2);
// dictionary is now IDictionary<int, string> with values from the database
```

Expression `ToDictionary` triggers the actual execution and the enumeration.

Create a named tuples enumeration and get the highest birth value example:

```csharp
using System.Linq;

//...
IEnumerable<(int id, string name, DateTime birth)> results = connection.Read<int, string, DateTime>("select id, name, birth from table");
//...
var maxBirth = results.Max(t => t.birth);
```

Important notes:

> All database nulls are automatically converted to `null` where applicable. Use nullable types to avoid errors. For example `DateTime?` or `bool?`.

> Read methods are using mapping by the position of the tuple and therefore don't use any caching and have the lowest memory impact.