# Unit 3, Lesson 4 - Performing Batch Operations

As you learned in the [previous lesson](../lesson3/README.md), RavenDB
provides a low-level API that you can use to execute not trivial tasks.

In this lesson you will learn how to use operations to update 
a large amount of documents answering a certain criteria.

## The Need to Batch Operations

Sometimes you will need to update or delete a large amount of documents
answering a certain criteria.

Using SQL it would be easy. You just need to use the `UPDATE` and `DELETE`
statements.

```sql
UPDATE Products SET Price = Price * 1.1 WHERE Discontinued = false;
```

Many NoSQL databases don't support set based operations like these.

## RavenDB Approach for Batch Operations

Using RavenDB, the same queries and indexes that are used for data retrieval 
are used for the set based operations. The syntax defining which documents to
work on is exactly the same as you'd specified for those documents to be pulled 
from the store.

## Exercise: Increasing the `PricePerUnit` for non-discontinued products

In this exercise, you will learn how to increase prices of all
non-discontinued products.

### Step 1: Create a new project and install the `RavenDB.Client` package

Create a new console application named `BatchOperationsWithRavenDB` and add the `RavenDB.Client` package:

```
dotnet new console -n BatchOperationsWithRavenDB
cd BatchOperationsWithRavenDB
dotnet add package RavenDB.Client --version 7.2.10
```

### Step 2: Initialize the `DocumentStore`

Here we go again. Let's manage the `DocumentStore` using our great friend `DocumentStoreHolder` pattern.
Add a new file named `DocumentStoreHolder.cs`:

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

### Step 3: Performing a batch operation

We now have everything we need to perform a batch operation. Let's do it. Replace the content of
`Program.cs` with:

```csharp
using Raven.Client.Documents.Operations;

var operation = await DocumentStoreHolder.Store
    .Operations
    .SendAsync(new PatchByQueryOperation("""
        from Products as p
        where p.Discontinued = false
        update
        {
            p.PricePerUnit = p.PricePerUnit * 1.1
        }
        """));

await operation.WaitForCompletionAsync();
```

The server runs the operation in the background. `SendAsync` returns as soon as the server has
accepted it, and `WaitForCompletionAsync` waits until all matching documents are updated.

There is a very good list of examples available on the [RavenDB documentation](https://docs.ravendb.net/documents/patching-documents/patch-multiple-documents/client-api). 


Run it and check the results!

## Before you go ...

You just learned how to update documents in the server without having to load
it in the client side. This is an extremely powerful concept. But remember
*"With great powers comes great responsibility"*.

## Great job! 

**Let's move onto [Lesson 5](../lesson5/README.md).**
