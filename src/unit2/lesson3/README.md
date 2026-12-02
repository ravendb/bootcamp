# Unit 2, Lesson 3 - Multi-Map Indexes

In the [previous lesson](../lesson2/README.md), you learned how to create
indexes with a single map function, and it is going to operate on a
single collection.

In this lesson you will learn how to create `multi-map indexes`.

## Why Create a `Multi-Map` Index?

Using the Northwind database, assume you need to search for a particular
person. It could be an employee, a company's contact, or a supplier's
contact. How could you do that? Multiple queries? Using RavenDB you can
do that using a single query with an index that maps multiple collections.

## Exercise: Creating your first multi-map index using the C# API

As you learned in the [previous lesson](../lesson2/README.md), you can create indexes using the
`RavenDB Management Studio` or using the C# API.

In this exercise you will learn how to create a multi-map index using the C# API and you
will use the `Northwind` database. You will write a program that allows the user to
search people from multiple collections (employees, companies and suppliers).

### Step 1: Create a new project and install the `RavenDB.Client` package

Create a new console application named `MultimapIndexes` and add the `RavenDB.Client` package:

```
dotnet new console -n MultimapIndexes
cd MultimapIndexes
dotnet add package RavenDB.Client --version 7.2.10
```

### Step 2: Write the model classes

As you learned, you don't need to write "complete" model classes when you are only reading
from the database. For this lesson, you will just need the names and IDs. Add a new file
named `Models.cs`:

````csharp
public class Employee
{
    public string? Id { get; set; }
    public string? FirstName { get; set; }
    public string? LastName { get; set; }
}

public class Contact
{
    public string? Name { get; set; }
}

public class Company
{
    public string? Id { get; set; }
    public Contact? Contact { get; set; }
}

public class Supplier
{
    public string? Id { get; set; }
    public Contact? Contact { get; set; }
}
````

### Step 3: Write the `Multi-map index definition`

Every time you create a multi-map index, the index definition class inherits from `AbstractMultiMapIndexCreationTask`.
Add a new file named `People_Search.cs`:

````csharp
using Raven.Client.Documents.Indexes;

public class People_Search : AbstractMultiMapIndexCreationTask<People_Search.Result>
{
    public class Result
    {
        public string? SourceId { get; set; }
        public string? Name { get; set; }
        public string? Type { get; set; }
    }

    public People_Search()
    {
        AddMap<Company>(companies =>
            from company in companies
            select new Result
            {
                SourceId = company.Id,
                Name = company.Contact!.Name,
                Type = "Company's contact"
            });

        AddMap<Supplier>(suppliers =>
            from supplier in suppliers
            select new Result
            {
                SourceId = supplier.Id,
                Name = supplier.Contact!.Name,
                Type = "Supplier's contact"
            });

        AddMap<Employee>(employees =>
            from employee in employees
            select new Result
            {
                SourceId = employee.Id,
                Name = $"{employee.FirstName} {employee.LastName}",
                Type = "Employee"
            });

        Index(entry => entry.Name, FieldIndexing.Search);

        Store(entry => entry.SourceId, FieldStorage.Yes);
        Store(entry => entry.Name, FieldStorage.Yes);
        Store(entry => entry.Type, FieldStorage.Yes);
    }
}
````

You can define as many `map functions` as you need. Each map function is defined using
the `AddMap` method and has to produce the same output type. The "source" collection is specified
by the generic parameter type you specify in the `AddMap` function.

> The map functions never run as C# on your machine. RavenDB translates them and runs them on
> the server, where a missing `Contact` doesn't cause an error. The `!` in `Contact!.Name` only
> tells the compiler not to warn you that `Contact` could be `null` (you can't use `?.` in an
> index definition).

The `Index` method here was used to mark the `Name` property as `Search`
which enables full text search with this field.

The `Store` method was used to enable projections and to store that defined properties along with the Index. Thereby, the return of searched data comes from the Index, instead of having to load the document and get the fields from it. In most cases, this isn't an interesting optimization. RavenDB is already heavily optimized toward loading documents. Use this when you are creating new values in the indexing function and want to project them, not merely skip the (pretty cheap) loading of the document.

### Step 4: Initialize the `DocumentStore` and register the index on the server

Again, let's do it using our good friend pattern `DocumentStoreHolder`. Add a new file named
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

In the [previous lesson](../lesson2/README.md), you learned how to register
each index definition individually. It's a lot easier to ask the
client API to find all indexes classes automatically and send them all together to the server.
You can do that using the `IndexCreation.CreateIndexes` method.

The `DocumentStoreHolder` is the perfect place for registering indexes on the
server. It runs once, when the application starts.

### Step 5: Write the search utility function

Here we have a very special piece of code. Replace the content of `Program.cs` with the
following. You will add the code that calls it in the next step.

````csharp
using Raven.Client.Documents;
using Raven.Client.Documents.Session;

static async Task<List<People_Search.Result>> SearchAsync(
    IAsyncDocumentSession session,
    string searchTerms)
{
    return await session.Query<People_Search.Result, People_Search>()
        .Search(r => r.Name, searchTerms)
        .ProjectInto<People_Search.Result>()
        .ToListAsync();
}
````

The `Search` method allows us to perform advanced querying using all the power
of the search engine, including wildcards.

> RavenDB allows you to search by using such queries, but you have to be aware that leading wildcards drastically slow down searches. Consider if you really need to find substrings. In most cases, looking for whole words is enough. There are also other alternatives for searching without expensive wildcard matches, like indexing a reversed version of the text field or creating a custom analyzer.

Here we are only accepting a list of terms and projecting
the results directly from index stored values into a common result format.

### Step 6: Use the `Search` utility function

Add the following at the top of `Program.cs`, below the `using` lines and above the
`SearchAsync` function:

````csharp
while (true)
{
    Console.Write("\nSearch terms (empty to exit): ");
    var searchTerms = Console.ReadLine();

    if (string.IsNullOrWhiteSpace(searchTerms)) break;

    using var session = DocumentStoreHolder.Store.OpenAsyncSession();

    foreach (var result in await SearchAsync(session, searchTerms))
    {
        Console.WriteLine($"{result.SourceId}\t{result.Type}\t{result.Name}");
    }
}
````

We open a new session for each search. A session is meant to be short-lived: by default it
allows 30 requests, so a single session for the whole program would fail after 30 searches.

This code asks the user to provide some search terms. Then it displays the
search results.

Note that the index did its work in advance, at indexing time. The query doesn't
scan the documents in the three collections. It only looks up the search terms
in the index.

![creating new index](media/unit2-multi-map-output.png)

## Some Words About Projections

In the previous exercise you created an inner class named `Result`. Right? This
class was used to provide projections. Projections are a way to collect several
fields from a document, instead of working with the whole document.

In the index definition, we instructed RavenDB to store the fields in the index. So
when querying, the documents will not be loaded from storage and all the data will come
directly from the index.   

## Great Job!

Before you proceed, I strongly recommend that you try creating a multi-map index
using the `RavenDB Management Studio`. You will see how easy it is.

**Let's move onto [Lesson 4](../lesson4/README.md).**
