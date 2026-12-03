# Unit 3, Lesson 1 - Revisions

Hello and welcome to Unit 3. You already know the basics of using RavenDB. It is time to get started using some more advanced features.

In this lesson you will learn how to enable document revisions on your databases.

## What are Revisions?

When revisions are enabled, every time you create, update, or even delete a document, RavenDB stores a snapshot (revision) of it. This is useful when you need to track the history of your documents or keep a full audit trail.

You can choose to keep track of the last N revisions. If necessary, you could "track everything".

## How to Enable Revisions

You can configure revisions in the Studio, under `Settings` → `Document Revisions`:

![Enabling revisions](media/enabling_revisions.png)

There are two kinds of configurations:

* **Defaults** apply to every collection that doesn't have its own configuration.
* **Collections** configurations apply to one collection and override the defaults.

RavenDB only creates revisions for documents covered by an enabled configuration. If you loaded
the sample data, you will already see a configuration for the `Orders` collection, and the
`Conflicting Document Defaults`, which only apply to documents in conflict.

Each configuration has these options:

*   **Purge revisions on document delete**: delete a document's revisions when the document is deleted.
*   **Set the number of revisions to keep**: keep only the latest N revisions.
*   **Set the number of revisions to keep by age**: keep revisions for a minimum time before they can be removed.
*   **Set the number of revisions to delete upon document update**: limit how many old revisions are removed at once when a document is updated.

You can also configure revisions programmatically, following the [online documentation](https://docs.ravendb.net/document-extensions/revisions/overview).

## Exercise: Enable revisions for the `Employees` collection

Let's start by enabling revisions for the `Employees` collection.

### Step 1: Open the Northwind database
Open the `RavenDB Management Studio`, then open the Northwind database.

### Step 2: Open the `Document Revisions` view
In the left panel, select `Settings`, then `Document Revisions`.

### Step 3: Set up revisions for the Employees collection

* In the `Collections` section, click `Add new`. (The `Defaults` section has its own `Add new`
  button, which would create a configuration for all collections.)
* Select the `Employees` collection.
* Enable `Set the number of revisions to keep` and enter 2. (Without a license, RavenDB runs
  under AGPL and allows at most 2 revisions here. With the free Developer license
  you can keep more. See [Unit 1, Lesson 1](../../unit1/lesson1/README.md#getting-a-free-developer-license).)
* Click `New config`.
* Click `Save` at the top of the page.

![Limit of revisions](media/j3j2jdk3ksdk2kfdk2kk23v23.png)

You can test revisions by editing a document directly in the Studio. Edit any Employee document,
save it, and open the `Revisions` tab on the right to see the list of revisions.

![Revisions list](media/revisions.png)

## Retrieving Revisions from a Document

Retrieving revisions for a document is pretty simple.

Create a new console application named `Revisions` and add the `RavenDB.Client` package:

```
dotnet new console -n Revisions
cd Revisions
dotnet add package RavenDB.Client --version 7.2.10
```

Add the `DocumentStoreHolder.cs` file from [Unit 1, Lesson 4](../../unit1/lesson4/README.md) and
the [NorthwindModels.cs](../../unit1/lesson5/NorthwindModels.cs) file from Unit 1, Lesson 5. Then
replace the content of `Program.cs` with:

```csharp
using NorthwindModels;

using var session = DocumentStoreHolder.Store.OpenAsyncSession();

var revisions = await session.Advanced.Revisions
    .GetForAsync<Employee>("employees/7-A");

foreach (var revision in revisions)
{
    Console.WriteLine($"{revision.FirstName} {revision.LastName} - {revision.Title}");
}
```

Revisions are returned newest first.

## Great Job!

**Let's move onto [Lesson 2](../lesson2/README.md).**
