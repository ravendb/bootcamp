# Unit 2, Lesson 4 - Mapping, Filtering, and Reducing

In the [previous lesson](../lesson3/README.md), you learned how to create
multi-map indexes. That was amazing, right?

In this lesson you will learn how to create `Map-Reduce indexes`.

## What is Map-Reduce?

In essence, it is a way to take a big task and divide it into discrete
tasks that can be done in parallel.

A Map-Reduce process is composed of a `Map` function that projects data from
documents into a common output (expected) and a `Reduce` function that performs
a summary operation.

I strongly recommend you to read this [blog post](https://ayende.com/blog/179938/ravendb-4-0-unsung-heroes-map-reduce).

Still confused? Let's write some code and make it clearer.

## Exercise: Your First Map-Reduce Index

The best way to learn about Map-Reduce indexes is to write some code.

In this first exercise, let's perform a very simple task. Let's just
count the number of products for each category.

Let's do it using the C# API.

### Step 1: Create a new project and install the `RavenDB.Client` package

Create a new console application named `MapReduceIndexes` and add the `RavenDB.Client` package:

```
dotnet new console -n MapReduceIndexes
cd MapReduceIndexes
dotnet add package RavenDB.Client --version 7.2.10
```

### Step 2: Write the model classes

You don't need to write "complete" model classes when you are only reading
from the database. Add a new file named `Models.cs`:

````csharp
public class Category
{
    public string? Name { get; set; }
}

public class Product
{
    public string? Category { get; set; }
}
````

Everything we need is here. In the `Product` documents, the category
is specified by the Id in the `Category` property.

### Step 3: Write the `Map-Reduce index definition`

One way to create a Map-Reduce index definition is inheriting from `AbstractIndexCreationTask`.

In the [previous lesson](../lesson3/README.md), you learned how to create multi-map indexes.
It's important you know that you can combine the power of multi-map with map-reduce by
providing multiple map functions.

Add a new file named `Products_ByCategory.cs`:

````csharp
using Raven.Client.Documents.Indexes;

public class Products_ByCategory : AbstractIndexCreationTask<Product, Products_ByCategory.Result>
{
    public class Result
    {
        public string? Category { get; set; }
        public int Count { get; set; }
    }

    public Products_ByCategory()
    {
        Map = products =>
            from product in products
            select new Result
            {
                Category = product.Category,
                Count = 1
            };

        Reduce = results =>
            from result in results
            group result by result.Category into g
            select new Result
            {
                Category = g.Key,
                Count = g.Sum(x => x.Count)
            };
    }
}
````

There are some points to note here. RavenDB runs the map and reduce steps one after another,
in the same transaction. The map step produces map entries, which are stored in reduce trees
(B+trees). Then the reduce worker processes them in the same transaction.

The output from the `Map` and `Reduce` steps needs to be the same. This
allows the engine to perform multiple reduce stages. The second type parameter of
`AbstractIndexCreationTask<Product, Products_ByCategory.Result>` is that shape. Using
`select new Result { ... }` in both steps (instead of anonymous objects) lets the compiler check
that they match.

### Step 4: Initialize the `DocumentStore` and register the index on the server

Let's do it using our good friend pattern `DocumentStoreHolder`. Add a new file named
`DocumentStoreHolder.cs`:

````csharp
using Raven.Client.Documents;
using Raven.Client.Documents.Indexes;

public static class DocumentStoreHolder
{
    private static readonly Lazy<IDocumentStore> LazyStore = new(() =>
    {
        var store = new DocumentStore
        {
            Urls = ["http://localhost:8080"],
            Database = "Northwind"
        };

        store.Initialize();

        // Send all index definitions in this project to the server
        IndexCreation.CreateIndexes(typeof(DocumentStoreHolder).Assembly, store);

        return store;
    });

    public static IDocumentStore Store => LazyStore.Value;
}
````

We are asking the client API to find all indexes classes automatically and send them altogether to the server.
You can do that using the `IndexCreation.CreateIndexes` method.

### Step 5: Consuming the index

Now we are ready to perform some queries. Replace the content of `Program.cs` with:

````csharp
using Raven.Client.Documents;

using var session = DocumentStoreHolder.Store.OpenAsyncSession();

var results = await session
    .Query<Products_ByCategory.Result, Products_ByCategory>()
    .Include(x => x.Category)
    .ToListAsync();

foreach (var result in results)
{
    var category = await session.LoadAsync<Category>(result.Category);
    Console.WriteLine($"{category.Name} has {result.Count} items.");
}
````

This will list all the categories of the products. Remember that the `Include` function
ensures that all data is returned from the server in a single response, so the `LoadAsync`
calls in the loop don't go to the server again.

If you are trying to figure out how to do this query using RQL,
here it is:

```sql
from index 'Products/ByCategory'
include Category
```

## Exercise: Employee of the month

In Northwind, we have employees and orders. In this exercise you will
create an index that will select the "Employee of the Month", which
will be the employee with the most sales in a particular month.

This exercise picks up right where the previous one left off.

### Step 1: Write the model classes

Let's add two more model classes to `Models.cs`:

````csharp
public class Order
{
    public string? Employee { get; set; }
    public DateTime OrderedAt { get; set; }
}

public class Employee
{
    public string? FirstName { get; set; }
    public string? LastName { get; set; }
}
````

### Step 2: Write the `Map-Reduce index definition`

Add a new file named `Employees_SalesPerMonth.cs`:

````csharp
using Raven.Client.Documents.Indexes;

public class Employees_SalesPerMonth : AbstractIndexCreationTask<Order, Employees_SalesPerMonth.Result>
{
    public class Result
    {
        public string? Employee { get; set; }
        public string? Month { get; set; }
        public int TotalSales { get; set; }
    }

    public Employees_SalesPerMonth()
    {
        Map = orders =>
            from order in orders
            select new Result
            {
                Employee = order.Employee,
                Month = order.OrderedAt.ToString("yyyy-MM"),
                TotalSales = 1
            };

        Reduce = results =>
            from result in results
            group result by new
            {
                result.Employee,
                result.Month
            }
            into g
            select new Result
            {
                Employee = g.Key.Employee,
                Month = g.Key.Month,
                TotalSales = g.Sum(x => x.TotalSales)
            };
    }
}
````
The difference here is that you are grouping by two fields.

### Step 3: Consuming the index

Now we are ready to perform some queries. Replace the content of `Program.cs` with:

````csharp
using Raven.Client.Documents;

using var session = DocumentStoreHolder.Store.OpenAsyncSession();

var query = session
    .Query<Employees_SalesPerMonth.Result, Employees_SalesPerMonth>()
    .Include(x => x.Employee);

var results = await (
    from result in query
    where result.Month == "1998-03"
    orderby result.TotalSales descending
    select result
).ToListAsync();

foreach (var result in results)
{
    var employee = await session.LoadAsync<Employee>(result.Employee);
    Console.WriteLine($"{employee.FirstName} {employee.LastName} made {result.TotalSales} sales.");
}
````

Before you go, have a look at the Map-Reduce Visualizer.

## The Map-Reduce Visualizer

If you want to understand better what is going on when using Map/Reduce, you
can use the `Map-Reduce Visualizer` tool. It is available in the `Indexes` section.

![creating new index](media/a92uh2jlj43rj3ndj3ndj2jd2.png)

## Great Job! 

**Let's move onto [Lesson 5](../lesson5/README.md).**
