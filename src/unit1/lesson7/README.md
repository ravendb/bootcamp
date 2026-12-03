# Unit 1, Lesson 7 - Storing, Modifying, and Deleting Documents

In this lesson, you will learn how to store, modify, and delete documents.

## Quick Start
Storing, modifying, and deleting documents is extremely easy with RavenDB.

Let me provide you a quick start demo.

````csharp
// storing a new document
string? categoryId;
using (var session = DocumentStoreHolder.Store.OpenSession())
{
    var newCategory = new Category
    {
        Name = "My New Category",
        Description = "Description of the new category"
    };

    session.Store(newCategory);
    categoryId = newCategory.Id;
    session.SaveChanges();
}

// loading and modifying
using (var session = DocumentStoreHolder.Store.OpenSession())
{
    var storedCategory = session
        .Load<Category>(categoryId);

    storedCategory.Name = "abcd";

    session.SaveChanges();
}

// deleting
using (var session = DocumentStoreHolder.Store.OpenSession())
{
    session.Delete(categoryId);
    session.SaveChanges();
}
````

Any .NET object can be stored by RavenDB. It only needs to be serializable to
JSON.

The `Store` method is responsible to register the "storing" intention in the session.
You can access the document right after the `Store` call was made, even though the document
was not saved to the database yet. The `SaveChanges` method applies the registered
actions in the session to the database.

When you change the state of an entity, the session is smart enough to detect it and
update the matching document on the server side. The session keeps track of all the
entities you have loaded (with `Load` or `Query` methods), and when you call `SaveChanges`,
all changes to those entities are sent to the database in a *single remote call*.

The `Delete` method, which we have used in the last part of the code will delete the
matching document on the server side. You can provide the document ID or an
entity instance.

**All the changes are applied on the server side only after you call the `SaveChanges` method.**

> Each part of this demo opens its own session, so it uses `using (...) { }` blocks to end each
> session before the next one starts. Elsewhere in the bootcamp we use the shorter
> `using var session = ...;` form, which keeps the session until the end of the method.

> The session implements the Unit of Work pattern. Learn more reading the [official documentation](https://docs.ravendb.net/client-api/session/what-is-a-session-and-how-does-it-work).

## Modifying Documents with the `Store` Method

Beyond saving a new entity, the `Store` method is also used to associate entities
of existing documents within the session. This is common in web applications. You
have one endpoint that sends the entity to the user, which modifies that entity and
then sends it back to your web application. You have a live entity instance, but
it is not loaded by the session or tracked by it. At that point, you have to
call the `Store` method on that entity, and because it doesn't have a null document
ID, it will be treated as an existing document and overwrite the previous version
on the database side.

````csharp
public class CategoryRepository
{
    // ...
    public void Update(Category category)
    {
        using var session = DocumentStoreHolder.Store.OpenSession();
        session.Store(category);
        session.SaveChanges();
    }
    // ...
}
````

`SaveChanges` should be called only once per session.

## Exercise: Creating a Basic Contacts CRUD

In this exercise we will create a `Console Application` to manage a basic
list of contacts.

### Step 1: Create a new project and install the `RavenDB.Client` package

Create a new console application named `ContactsManager` and add the `RavenDB.Client` package:

```
dotnet new console -n ContactsManager
cd ContactsManager
dotnet add package RavenDB.Client --version 7.2.10
```

### Step 2: Initialize the `DocumentStore`

Let's do it using our good friend pattern `DocumentStoreHolder`. You learned about it in
[Lesson 4](../lesson4/README.md).

This time the holder also creates the `ContactsManager` database if it doesn't exist yet. The next
time you run your application, the database already exists and your application reuses it.

Add a new file named `DocumentStoreHolder.cs`:

````csharp
using Raven.Client.Documents;
using Raven.Client.ServerWide;
using Raven.Client.ServerWide.Operations;

public static class DocumentStoreHolder
{
    private static readonly Lazy<IDocumentStore> LazyStore = new(() =>
    {
        var store = new DocumentStore
        {
            Urls = ["http://localhost:8080"],
            Database = "ContactsManager"
        };

        store.Initialize();

        // Create the database if it doesn't exist yet
        var databaseRecord = store.Maintenance.Server.Send(new GetDatabaseRecordOperation(store.Database));

        if (databaseRecord == null)
        {
            store.Maintenance.Server.Send(new CreateDatabaseOperation(new DatabaseRecord(store.Database)));
        }

        return store;
    });

    public static IDocumentStore Store => LazyStore.Value;
}
````

### Step 3: Create the model class

In this exercise we will use a very simple model class. Add a new file named `Contact.cs`:

````csharp
public class Contact
{
    public string? Id { get; set; }
    public string? Name { get; set; }
    public string? Email { get; set; }
}
````

### Step 4: Implementing a basic options menu

Now let's write some application code. Replace the content of `Program.cs` with a basic console
menu that lets the user select which operation should be executed. The operations are empty
local functions for now. You will implement them in the next steps.

````csharp
using static System.Console;

while (true)
{
    WriteLine("Please, press:");
    WriteLine("C - Create");
    WriteLine("R - Retrieve");
    WriteLine("U - Update");
    WriteLine("D - Delete");
    WriteLine("Q - Query all contacts");

    var input = ReadKey();

    WriteLine("\n------------");

    switch (input.Key)
    {
        case ConsoleKey.C:
            CreateContact();
            break;
        case ConsoleKey.R:
            RetrieveContact();
            break;
        case ConsoleKey.U:
            UpdateContact();
            break;
        case ConsoleKey.D:
            DeleteContact();
            break;
        case ConsoleKey.Q:
            QueryAllContacts();
            break;
        default:
            return;
    }

    WriteLine("------------");
}

static void CreateContact() { }
static void RetrieveContact() { }
static void UpdateContact() { }
static void DeleteContact() { }
static void QueryAllContacts() { }
````

### Step 5: Implementing the logic to create a new contact

Replace the empty `CreateContact` function with:

````csharp
static void CreateContact()
{
    using var session = DocumentStoreHolder.Store.OpenSession();

    WriteLine("Name: ");
    var name = ReadLine();

    WriteLine("Email: ");
    var email = ReadLine();

    var contact = new Contact
    {
        Name = name,
        Email = email
    };

    session.Store(contact);

    WriteLine($"New Contact ID {contact.Id}");

    session.SaveChanges();
}
````

### Step 6: Retrieving information

````csharp
static void RetrieveContact()
{
    WriteLine("Enter the contact id: ");
    var id = ReadLine();
    var contactsReference = $"contacts/{id}-A";

    using var session = DocumentStoreHolder.Store.OpenSession();
    var contact = session.Load<Contact>(contactsReference);

    if (contact == null)
    {
        WriteLine("Contact not found.");
        return;
    }

    WriteLine($"Name: {contact.Name}");
    WriteLine($"Email: {contact.Email}");
}
````

### Step 7: Updating a contact

````csharp
static void UpdateContact()
{
    WriteLine("Enter the contact id: ");
    var id = ReadLine();
    var contactsReference = $"contacts/{id}-A";

    using var session = DocumentStoreHolder.Store.OpenSession();
    var contact = session.Load<Contact>(contactsReference);

    if (contact == null)
    {
        WriteLine("Contact not found.");
        return;
    }

    WriteLine($"Actual name: {contact.Name}");
    WriteLine("New name: ");
    contact.Name = ReadLine();

    WriteLine($"Actual email: {contact.Email}");
    WriteLine("New email address: ");
    contact.Email = ReadLine();

    session.SaveChanges();
}
````

### Step 8: Deleting a contact

````csharp
static void DeleteContact()
{
    WriteLine("Enter the contact id: ");
    var id = ReadLine();
    var contactsReference = $"contacts/{id}-A";

    using var session = DocumentStoreHolder.Store.OpenSession();
    var contact = session.Load<Contact>(contactsReference);

    if (contact == null)
    {
        WriteLine("Contact not found.");
        return;
    }

    session.Delete(contact);
    session.SaveChanges();
}
````

### Step 9: List all contacts

````csharp
static void QueryAllContacts()
{
    using var session = DocumentStoreHolder.Store.OpenSession();
    var contacts = session.Query<Contact>().ToList();

    foreach (var contact in contacts)
    {
        WriteLine($"{contact.Id} - {contact.Name} - {contact.Email}");
    }

    WriteLine($"{contacts.Count} contacts found.");
}
````

It is important to say that all contacts will be returned. 

## Transactions! Transactions!

In RavenDB all actions performed on documents are fully ACID (Atomicity,
Consistency, Isolation, and Durability). All these constraints are ensured
when you use a session and call the `SaveChanges` method. 

This is a great thing! 

Unlike many other NoSQL databases, RavenDB is an ACID
database. We were the first to become ACID over 10 years ago. 

More information is available on the [official documentation](https://docs.ravendb.net/client-api/faq/transaction-support)

## Great Job!

**Congratulations! You know the basics of RavenDB.**
