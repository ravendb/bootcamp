# Unit 3, Lesson 3 - Getting started with Operations and Commands

You already know the basics of RavenDB. But
there are a lot of specifics that can help you to create amazing solutions.

In this lesson you will learn about RavenDB Operations and Commands. For the most part, that is
something you rarely need to use. But is good to know that this is available, just
in case.

## What are RavenDB Operations and Commands?

Using Operations and Commands you can manipulate data and change
configuration on a server. But isn't this exactly what you do using
the `session` object?

The `session` is a high level interface to RavenDB which provides the identity map
and LINQ queries. But if you want do something in the low-level, then you should
start using the Operations. Also, there are operations for Database Maintenance, Server Maintenance and Patching

There is an exhaustive list of RavenDB operations available in the [official documentation](https://docs.ravendb.net/client-api/operations/what-are-operations).

## First-Time Using RavenDB Operations and Commands

You already used a command in the [previous lesson](../lesson2/README.md) to get
the metadata information from the server. Let's recall it.

````csharp
using Raven.Client.Documents.Commands;
using Sparrow.Json;

using var session = DocumentStoreHolder.Store.OpenAsyncSession();

var command = new GetDocumentsCommand(
    DocumentStoreHolder.Store.Conventions, "products/1-A", includes: null, metadataOnly: true);

await session.Advanced.RequestExecutor.ExecuteAsync(command, session.Advanced.Context);

var result = (BlittableJsonReaderObject)command.Result.Results[0];
var metadata = (BlittableJsonReaderObject)result["@metadata"];

foreach (var propertyName in metadata.GetPropertyNames())
{
    metadata.TryGet<object>(propertyName, out var value);
    Console.WriteLine($"{propertyName}: {value}");
}
````

The `GetDocumentsCommand` method exposes a low-level way to get the metadata from a potentially large document without loading it.

## Exercise: Adding an order's line into an order document without loading the entire document

Consider the document `orders/816-A` from the Northwind database.

````json
{
    "Company": "companies/37-A",
    "Employee": "employees/3-A",
    "Freight": 81.73,
    "Lines": [
        {
            "Discount": 0.0,
            "PricePerUnit": 14.0,
            "Product": "products/34-A",
            "ProductName": "Sasquatch Ale",
            "Quantity": 30
        },
        {
            "Discount": 0.1,
            "PricePerUnit": 18.4,
            "Product": "products/40-A",
            "ProductName": "Boston Crab Meat",
            "Quantity": 40
        },
        {
            "Discount": 0.1,
            "PricePerUnit": 9.65,
            "Product": "products/41-A",
            "ProductName": "Jack's New England Clam Chowder",
            "Quantity": 30
        }
    ],
    "OrderedAt": "1998-04-30T00:00:00.0000000",
    "RequireAt": "1998-05-28T00:00:00.0000000",
    "ShipTo": {
        "City": "Cork",
        "Country": "Ireland",
        "Line1": "8 Johnstown Road",
        "Line2": null,
        "Location": {
            "Latitude": 51.9126151,
            "Longitude": -8.3223801
        },
        "PostalCode": null,
        "Region": "Co. Cork"
    },
    "ShipVia": "shippers/2-A",
    "ShippedAt": "1998-05-06T00:00:00.0000000",
    "@metadata": {
        "@collection": "Orders"
    }
}
````

What if you want to add an order's line? Would we need to load the entire document? No!

### Step 1: Create a new project and install `RavenDB.Client` package

Create a new console application named `UsingCommands` and add the `RavenDB.Client` package:

```
dotnet new console -n UsingCommands
cd UsingCommands
dotnet add package RavenDB.Client --version 7.2.10
```

### Step 2: Initialize the `DocumentStore`

Let's manage the `DocumentStore` using our great friend `DocumentStoreHolder` pattern. Add a new
file named `DocumentStoreHolder.cs`:

````csharp
using Raven.Client.Documents;

public static class DocumentStoreHolder
{
    private static readonly Lazy<IDocumentStore> LazyStore =
        new(() => new DocumentStore
        {
            Urls = ["http://localhost:8080"],
            Database = "Northwind"
        }.Initialize());

    public static IDocumentStore Store => LazyStore.Value;
}
````

Remember to have started the RavenDB server.

### Step 3: Update the document using a `PatchCommand`

It's easy to change the document.

We can use the untyped API, which is useful when you don't have
C# types to represent your model. Replace the content of `Program.cs` with:

````csharp
using Raven.Client.Documents.Commands.Batches;
using Raven.Client.Documents.Operations;

using var session = DocumentStoreHolder.Store.OpenAsyncSession();

session.Advanced.Defer(new PatchCommandData(
    id: "orders/816-A",
    changeVector: null,
    patch: new PatchRequest
    {
        Script = "this.Lines.push(args.NewLine)",
        Values =
        {
            ["NewLine"] = new
            {
                Product = "products/1-A",
                ProductName = "Chai",
                PricePerUnit = 18M,
                Quantity = 1,
                Discount = 0
            }
        }
    },
    patchIfMissing: null));

await session.SaveChangesAsync();
````

In this example, you used the `Patch` command which performs partial document updates without having to load,
modify, and save a full document. The `Script` needs to be in JavaScript.

You can use the typed version as well:

```csharp
using var session = DocumentStoreHolder.Store.OpenAsyncSession();

session.Advanced.Patch<Order, OrderLine>("orders/816-A",
    x => x.Lines,
    lines => lines.Add(new OrderLine
    {
        Product = "products/1-A",
        ProductName = "Chai",
        PricePerUnit = 18M,
        Quantity = 1,
        Discount = 0
    }));

await session.SaveChangesAsync();

public class Order
{
    public List<OrderLine> Lines { get; set; } = [];
}

public class OrderLine
{
    public string? Product { get; set; }
    public string? ProductName { get; set; }
    public decimal PricePerUnit { get; set; }
    public int Quantity { get; set; }
    public decimal Discount { get; set; }
}
```

As usual, you don't need the complete model classes.

This version is a lot easier. Right?

## Great job! Onto Lesson 4!

Awesome! 

If you want to know more about Patching we recommend reading the [documentation](https://docs.ravendb.net/documents/patching-documents/patch-a-single-document/api-overview)

**Let's move onto [Lesson 4](../lesson4/README.md).**
