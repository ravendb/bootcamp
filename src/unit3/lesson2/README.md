# Unit 3, Lesson 2 - Document Metadata

It's time to learn about
an important RavenDB concept: Metadata.

## What is the Document Metadata?

The Metadata is a place that RavenDB uses to store additional information about the documents.

Every document in RavenDB has metadata attached to it. The metadata, like the
document data, is also stored in JSON format.

You can use it if you want or need.

## Exercise: Loading metadata using a document

In this exercise you will learn how to get access to a document metadata.

### Step 1: Create a new project and install the `RavenDB.Client` package

Create a new console application named `GettingMetadata` and add the `RavenDB.Client` package:

```
dotnet new console -n GettingMetadata
cd GettingMetadata
dotnet add package RavenDB.Client --version 7.2.10
```

### Step 2: Initialize the `DocumentStore`

Let's manage the `DocumentStore` using the `DocumentStoreHolder` pattern. Add a new file named
`DocumentStoreHolder.cs`:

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

Remember to start the RavenDB server.

### Step 3: Loading the metadata

Now, it's time to load a document metadata. Replace the content of `Program.cs` with:

````csharp
using var session = DocumentStoreHolder.Store.OpenAsyncSession();

var product = await session.LoadAsync<Product>("products/1-A");
var metadata = session.Advanced.GetMetadataFor(product);

foreach (var (key, value) in metadata)
{
    Console.WriteLine($"{key}: {value}");
}

public class Product { }
````

What are we doing here? First we are asking for an instance of the document. Then, using this instance,
we get the metadata.

This is the output on my machine:

````
@change-vector: A:8498-Q56UXGarTkGYEqeXrb0fmA
@collection: Products
@counters: System.Object[]
@flags: HasCounters, HasTimeSeries
@id: products/1-A
@last-modified: 2026-11-24T12:08:30.9435937Z
@timeseries: System.Object[]
````

`@counters` and `@timeseries` hold lists of names, which is why `Console.WriteLine` prints
them as `System.Object[]`. Your change vector and dates will be different.

### Step 4 (bonus): adding a property to the metadata

Once you have the metadata, you can modify it as you wish. The session tracks changes to both
the document and its metadata, and changes to either of those will cause the document to be
updated on the server once `SaveChanges` method has been called.

````csharp
using var session = DocumentStoreHolder.Store.OpenAsyncSession();

var product = await session.LoadAsync<Product>("products/1-A");
var metadata = session.Advanced.GetMetadataFor(product);

metadata["last-modified-by"] = "Oren Eini";
await session.SaveChangesAsync();

public class Product { }
````

## Some Words About the `@collection` Property

`@collection` specifies the name of the document collection. As you will learn soon,
you can change the value of a metadata property. But you should not try to do this with
`@collection`.

RavenDB engine does a lot of optimizations based on the collection name, and no support
whatsoever for changing it.

You can read more about collection concept [here](https://docs.ravendb.net/client-api/faq/what-is-a-collection)

## Exercise: Loading only document metadata

Sometimes you would like to get only the metadata information. It's easy with RavenDB.

This exercise picks up right where previous one left off. Replace the content of `Program.cs` with:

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

Instead of the session's `LoadAsync`, this sends a low-level command directly to the server.
`GetDocumentsCommand` needs the store's conventions, the document ID, the IDs of documents to
include (none here), and `metadataOnly: true` to get only the metadata.

Don't be afraid of these new types. Take your time to get comfortable with it.

## Great Job! 

**Let's move onto [Lesson 3](../lesson3/README.md).**
