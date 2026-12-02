# Unit 2, Lesson 1 - Getting started with indexes

## What Is a Full Scan?

In Unit-1 you wrote a query similar to the following:

````csharp
var orders = (
    from order in session.Query<Order>()
    where order.Company == "companies/1-A"
    orderby order.OrderedAt
    select order
    ).ToList();
````

Remembering RQL syntax:

```sql
from Orders
where Company = "companies/1-A"
order by OrderedAt
```

You might assume that the following pseudo code is run in the server side. Am I right?

````csharp
//..
var results = new List<Order>();

foreach (var o in GetDocumentsFor("Orders"))
{
    if (o.Company == "companies/1-A")
        results.Add(o);
}

var orderedResults = results.Sort((a,b) => a.OrderedAt.CompareTo(b.OrderedAt));
// ..
````

This approach is called a *full scan* (or a *table scan* in relational databases): every
document is checked against the predicate. That works fine for a small number of documents,
but it gets slower and slower as your data grows.

## RavenDB Uses Indexes to Speed Up the Queries

Instead of scanning, RavenDB answers every query from an index, even when you didn't create one.
Looking up a value in an index takes roughly *O(log N)* time, instead of the *O(N)* time
needed to check every document, so queries stay fast as the collection grows.

Whenever you run a query, the query optimizer looks for a suitable index.
**If there isn't one, the query optimizer creates an index for you** (an *auto index*)
and uses it for this query and for similar queries later.

## Exercise 1: Confirming that index can be automatically created
In this lesson you will confirm that RavenDB creates indexes automatically when it
is needed.

### Step 1: Access Northwind database using the Management Studio

Start RavenDB console (if you didn't do it yet), and using the web browser, access the
`RavenDB Management Studio` at the address `http://localhost:8080` (which is the
default address. Change it if you need). Then open the `Northwind` database which you
created in the previous unit ([Lesson 1](../../unit1/lesson1/README.md)).

### Step 2: Delete all the existing indexes
In the left panel, select `Indexes`, then `List of Indexes`. Check `Select all` and click
the `Delete` button.

![delete all indexes](media/a5s6d678fdsfdfsf8768s7fsdf786876a.png)

### Step 3: Create and execute a program which will perform a query

We could do the following query directly from RavenDB Management Studio. 

```sql
from Orders
where Company = "companies/1-A"
order by OrderedAt
```

Let's make it more interesting.

> **From now on, we use the async API.** In Unit 1 you used `OpenSession()`, which blocks
> while it waits for the server. Real applications (web apps, services) usually use the async
> version instead, so the thread can do other work while it waits. The API is the same, with
> `Async` added to the names:
>
> | Sync (Unit 1) | Async (from now on) |
> |---|---|
> | `store.OpenSession()` | `store.OpenAsyncSession()` |
> | `session.Load<T>(id)` | `await session.LoadAsync<T>(id)` |
> | `query.ToList()` | `await query.ToListAsync()` |
> | `session.SaveChanges()` | `await session.SaveChangesAsync()` |
>
> You can use `await` directly in a `Program.cs` with top-level statements.

Create a new console application named `IndexingSample` and add the `RavenDB.Client` package
(`dotnet add package RavenDB.Client --version 7.2.10`). Add the `DocumentStoreHolder.cs` file
from [Unit 1, Lesson 4](../../unit1/lesson4/README.md). Then replace the content of `Program.cs`
with the following:

````csharp
using Raven.Client.Documents;

using var session = DocumentStoreHolder.Store.OpenAsyncSession();

var orderIds = await (
    from order in session.Query<Order>()
    where order.Company == "companies/1-A"
    orderby order.OrderedAt
    select order.Id
).ToListAsync();

foreach (var id in orderIds)
{
    Console.WriteLine(id);
}

public class Order
{
    public string? Id { get; set; }
    public string? Company { get; set; }
    public DateTimeOffset OrderedAt { get; set; }
}
````

`ToListAsync` is an extension method, which is why `Program.cs` still needs
`using Raven.Client.Documents;`.

Note that the `Order` class only has the properties this example needs. That's safe: when you
load a document, change it and call `SaveChanges`, `Raven.Client` keeps the properties that are
not in your class instead of removing them from the stored document. You can change this
behavior with the `PreserveDocumentPropertiesNotFoundOnModel` convention.

### Step 4: Run the program

### Step 5: Confirm that a new index was automatically created

Return to the `Management Studio` and go to the `Indexes/List of Indexes` section. Surprise! A new
index named `Auto/Orders/ByCompanyAndOrderedAt` was created for you.

RavenDB chooses good names for "auto created indexes".

## Great Job!

**Let's move onto [Lesson 2](../lesson2/README.md) and learn how to create and index on your own.**
