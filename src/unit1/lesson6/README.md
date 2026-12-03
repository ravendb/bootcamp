# Unit 1, Lesson 6 - Querying Fundamentals in C# 

Querying is a large part of what a database does, and RavenDB doesn't disappoint.

As you learned in the lesson 2, querying with RavenDB is really easy. In this lesson, you will learn the fundamentals of querying using RavenDB in C#.

## LINQ Support via the `Query` Session Method

RavenDB takes full advantage of LINQ support in C#. This allows you to
express very natural queries on top of RavenDB in a strongly typed and safe
manner.

Queries allow you to load documents that match a particular predicate.

You get access to LINQ support via the `Query` method from the session object.

Like documents loaded via the `Load` call, documents that were loaded via
`Query` are managed by the session (unless you are doing a projection).

Unlike in relational databases, queries in RavenDB are fast by default and never scan your
documents. Every query is answered from an index. If you didn't create a suitable index,
RavenDB creates one for you. You will learn more about this in Unit 2.

## Exercise: Querying Orders of a Company

This time, you will write an application which requests a company ID. Then
you will list the orders made by this company.

I think you got the basics from the previous exercises so I will not repeat details that you already know.

### Step 1: Create a new project and install the `RavenDB.Client` package

Create a console application named `CompanyOrders` and add the `RavenDB.Client` package, as in
[Lesson 5](../lesson5/README.md).

### Step 2: Create the `DocumentStoreHolder`

Add the same `DocumentStoreHolder.cs` file as in Lesson 5.

### Step 3: Add Northwind model classes to your project

Add the same [NorthwindModels.cs](../lesson5/NorthwindModels.cs) file as in Lesson 5.

### Step 4: Request a company ID

Back to `Program.cs`, replace its content with a minimal user interface which requests a
company ID.

````csharp
using NorthwindModels;
using Raven.Client.Documents;
using static System.Console;

while (true)
{
    WriteLine("Please, enter a company id (0 to exit): ");

    if (!int.TryParse(ReadLine(), out var companyId))
    {
        WriteLine("Company # is invalid.");
        continue;
    }

    if (companyId == 0) break;

    QueryCompanyOrders(companyId);
}

WriteLine("Goodbye!");

static void QueryCompanyOrders(int companyId)
{
}
````

### Step 5: Query the orders for the specified company

With an ID, you can now query the orders. Replace the empty `QueryCompanyOrders` function with:

````csharp
static void QueryCompanyOrders(int companyId)
{
    var companyReference = $"companies/{companyId}-A";

    using var session = DocumentStoreHolder.Store.OpenSession();

    var orders = (
        from order in session.Query<Order>()
                             .Include(o => o.Company)
        where order.Company == companyReference
        select order
    ).ToList();

    var company = session.Load<Company>(companyReference);

    if (company == null)
    {
        WriteLine("Company not found.");
        return;
    }

    WriteLine($"Orders for {company.Name}");

    foreach (var order in orders)
    {
        WriteLine($"{order.Id} - {order.OrderedAt}");
    }
}
````

## Why Not Use RQL?

Using LINQ is natural for C# developers, but what if you want to discover the power of RQL?

```csharp
static void QueryCompanyOrders(int companyId)
{
    var companyReference = $"companies/{companyId}-A";

    using var session = DocumentStoreHolder.Store.OpenSession();

    var orders = session.Advanced
        .RawQuery<Order>("""
            from Orders
            where Company == $companyId
            include Company
            """)
        .AddParameter("companyId", companyReference)
        .ToList();

    var company = session.Load<Company>(companyReference);

    if (company == null)
    {
        WriteLine("Company not found.");
        return;
    }

    WriteLine($"Orders for {company.Name}");

    foreach (var order in orders)
    {
        WriteLine($"{order.Id} - {order.OrderedAt}");
    }
}
```

The `"""` marks a raw string literal, which lets you write the RQL query over several lines
exactly as you would in the Studio.

## Great Job! 

**Let's move on to [Lesson 7](../lesson7/README.md) and learn how to create, change and delete documents.**
