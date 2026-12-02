# Unit 1, Lesson 3 - Let's Code!

Until now, we were only using the Management Studio. Now it's time to write some code. 

In this lesson you will write some very simple C# programs which load data from the database.

You can also use Java, Node, Python, Ruby, Go... There are different
syntaxes but the main idea remains the same.

This lesson picks up right where [Lesson 2](../lesson2/README.md) left off.

## Exercise 1: Your First RavenDB Client Application

In this exercise we will write a very basic RavenDB client application. You
need the [.NET SDK](https://dotnet.microsoft.com/download). This bootcamp uses .NET 10, but any
supported version works.

### Step 1: Create a New Project and Install the `RavenDB.Client` Package

Create a new console application named `Northwind` and add the `RavenDB.Client` package:

```
dotnet new console -n Northwind
cd Northwind
dotnet add package RavenDB.Client --version 7.2.10
```

You can do the same from your IDE (Visual Studio, Rider, VS Code) if you prefer. The new
project's `Program.cs` uses top-level statements, so there is no `Main` method: the code
in the file runs from top to bottom.

You will need to add the `using` namespace at the top of `Program.cs`:

````csharp
using Raven.Client.Documents;
````

### Step 2: Initialize the `DocumentStore`

Replace the rest of `Program.cs` with the following code:

````csharp
using var documentStore = new DocumentStore
{
    Urls = ["http://localhost:8080"],
    Database = "Northwind"
};

documentStore.Initialize();
````

The document store is the starting point for all your interactions with RavenDB.

> A document store is the main client API object which establishes and manages the connection channel between an application and a database instance. 
It acts as the connection manager and also exposes methods to perform all operations that you can run against an associated server instance.
The document store object has an array of URL addresses to the cluster nodes. However, it can work against multiple databases that exist there.

> To learn more about the `DocumentStore`, access the [official documentation](https://docs.ravendb.net/client-api/what-is-a-document-store).

### Step 3: Load a Document from the Server

After creating an instance of the `DocumentStore` we are ready to interact with the
database.

After creating a RavenDB document store, we are ready to use the database server instance it is pointing at. For any operation we want to perform on the DB, we start by obtaining a new Session object from the document store. The Session object will contain everything needed to perform any operation necessary.

````csharp
using var session = documentStore.OpenSession();
var product = session.Load<dynamic>("products/1-A");
Console.WriteLine(product.Name);
````

RavenDB is schemaless. You don't need to create any class to load documents from the server.

> When you want to store data in a relational database, you first define a schema -
> a defined structure for the database which says what tables and columns exist and
> which data types each columns can hold. With RavenDB, storing and loading data is much
> more casual.

Here is the complete code of this exercise.

````csharp
using Raven.Client.Documents;

using var documentStore = new DocumentStore
{
    Urls = ["http://localhost:8080"],
    Database = "Northwind"
};

documentStore.Initialize();

using var session = documentStore.OpenSession();
var product = session.Load<dynamic>("products/1-A");
Console.WriteLine(product.Name);
````

Run it with `dotnet run`.

## Understanding the Concept of `Unique Identifiers`

There is no need to inform the source collection when loading
a document. It is possible because, as you learned in [Lesson 1](../lesson1/README.md), the collection
in RavenDB is just "virtual."

To load a document, you simply need to specify its ID. Any
string can be used as a document ID. RavenDB uses a default convention
where the collection name is used as a prefix followed by a unique value.

The document ID is equivalent for the primary key in a relational system. Unlike
a primary key which is unique per table, the document ID is unique per database.
This also means that whenever you store a new document using a key that is already used
by a document, that document will get overwritten with the new document data.

> You can learn more about how to work with document IDs reading the [official documentation](https://docs.ravendb.net/client-api/document-identifiers/working-with-document-identifiers)

## Exercise 2: Improving the Code with Some Types

This exercise picks up right where the previous one left off.

In the previous exercise we started loading data from the server without defining
any class. The schemaless nature of RavenDB, combined with the `dynamic` keyword in C#
allows us to work in a completely dynamic world. But for most things, we
do want some structure.

### Step 1: Introducing Model Classes

You could define a very basic model to handle our product information.

````csharp
public class Product
{
    public string? Id { get; set; }
    public string? Name { get; set; }
}
````

> The `?` marks the properties as nullable. New .NET projects warn you about properties that
> could be `null`, and since RavenDB is schemaless, any field can be missing from a document.

That's good enough if you just want to load partial information of the documents.
But you should always define or model classes as complete as possible.

In this exercise, you can ask the `Studio` to provide type information compatible with
Northwind through `Tasks` → `Create Sample Data` → `Show C# classes`.

You can also get the model class while editing a document: click the arrow next to
`Copy to Clipboard`, then `View the C# Class`. The Studio generates `string` properties; add
the `?` to them as above.

````csharp
public class Product
{
    public string? Name { get; set; }
    public string? Supplier { get; set; }
    public string? Category { get; set; }
    public string? QuantityPerUnit { get; set; }
    public float PricePerUnit { get; set; }
    public int UnitsInStock { get; set; }
    public int UnitsOnOrder { get; set; }
    public bool Discontinued { get; set; }
    public int ReorderLevel { get; set; }
}
````

You can see that there really isn't anything special about these classes. There
is no base class, attributes or even virtual members.

### Step 2: Using Your Model Class when Interacting with RavenDB

Starting to use model classes is really easy with RavenDB.

````csharp
using var session = documentStore.OpenSession();
var product = session.Load<Product>("products/1-A");
Console.WriteLine(product.Name);
````
The code is the same as before but you are using the `Product` class instead of `dynamic`.

It just works!

Here is the complete code for this exercise.

````csharp
using Raven.Client.Documents;

using var documentStore = new DocumentStore
{
    Urls = ["http://localhost:8080"],
    Database = "Northwind"
};

documentStore.Initialize();

using var session = documentStore.OpenSession();
var product = session.Load<Product>("products/1-A");
Console.WriteLine(product.Name);

public class Product
{
    public string? Name { get; set; }
    public string? Supplier { get; set; }
    public string? Category { get; set; }
    public string? QuantityPerUnit { get; set; }
    public float PricePerUnit { get; set; }
    public int UnitsInStock { get; set; }
    public int UnitsOnOrder { get; set; }
    public bool Discontinued { get; set; }
    public int ReorderLevel { get; set; }
}
````

> Classes must come after the top-level statements in `Program.cs`. You can also put them in
> their own files.

## Great job! 

The third lesson is done.

**Let's move on to [Lesson 4](../lesson4/README.md) and learn more about the `DocumentStore`.**
