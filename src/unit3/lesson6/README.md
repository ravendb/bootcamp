# Unit 3, Lesson 6 - Data Subscriptions - I Would Like to be Notified when an Important Event Happens

You already know the basics about how to use RavenDB and you are ready to move on. Please
note that there is an [extensive documentation](http://ravendb.net/docs) available online. You can learn more about other features like clustering, for example. There is much more to learn than we covered.

In this last lesson, you will learn how to work with Data Subscriptions.

## Data Subscriptions

It's simpler to explain this concept with an example. Consider the following query:

```sql
from Orders 
where Lines.length > 5
```

This would retrieve all the big orders from your database. But what if a new big order 
is added after you run this query. What if you want to be notified whenever a big order
occurs? 

## Exercise: Creating a Data Subscription

> Subscription workers connect to RavenDB's TCP port (`38888`), not only the HTTP port. If you
> run RavenDB in Docker, the container needs `-p 38888:38888`, as in the
> [Unit 1, Lesson 1](../../unit1/lesson1/README.md) command. If you started your container
> without it, recreate it with that command (your data is kept in the volumes). Otherwise the
> worker keeps trying to connect and never receives any documents.

Open the Studio and the Northwind database.

To create a Data Subscription, select `Tasks` in the left panel, then `Ongoing Tasks`.
Click on the `Add a Database Task` button. Then click on the `Subscription` card. You can find it
by scrolling down, or by checking `Subscriptions` under `Filter by category`.

![Subscription task](media/new_subscription_task.png)

RavenDB asks you for a Task Name (let's call it `Big Orders`) and a query. Let's use the very
same query as before.

![Big orders](media/big_orders.png)

You can try the subscription before saving it: open the test area and click `Run Test` to see
which documents match.

Save it!

## Exercise: Subscribing the Data Subscription

In this exercise, you will learn how to subscribe and consume a 
data subscription.

>Data subscriptions are consumed by clients, called subscription workers. 
In any given moment, **only one worker can be connected to a data subscription**. 
A worker connected to a data subscription receives a batch of documents and gets to process it. 
When it's done (depends on the code that the client gave the worker, can take from seconds to hours), 
it informs the server about the progress and the server is ready to send the next batch.

### Step 1: Create a new project and install the `RavenDB.Client` package

Create a new console application named `DataSubscriptions` and add the `RavenDB.Client` package:

```
dotnet new console -n DataSubscriptions
cd DataSubscriptions
dotnet add package RavenDB.Client --version 7.2.10
```

### Step 2: Initialize the `DocumentStore`

Let's manage the `DocumentStore` using our great friend the `DocumentStoreHolder` pattern. Add a new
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

### Step 3: Subscribing...

Subscriptions are consumed by processing batches of documents received from the server.
We need to get an instance of `SubscriptionWorker`. Replace the content of `Program.cs` with:

```csharp
using static System.Console;

await using var subscriptionWorker = DocumentStoreHolder.Store
    .Subscriptions
    .GetSubscriptionWorker<Order>("Big Orders");

// Called when the worker loses its connection and is about to reconnect.
subscriptionWorker.OnSubscriptionConnectionRetry += exception =>
    WriteLine($"Connection lost, retrying: {exception.Message}");

WriteLine("Waiting for big orders... Press Ctrl+C to exit.");

try
{
    // Run() keeps processing batches until the subscription stops.
    await subscriptionWorker.Run(batch =>
    {
        foreach (var order in batch.Items)
        {
            // business logic here.
            WriteLine(order.Id);
        }
    });
}
catch (Exception e)
{
    // For example, the subscription was deleted or the server can't be reached.
    WriteLine($"Subscription stopped: {e.Message}");
}

public class Order
{
    public string? Id { get; set; }
}
```

The worker only needs the properties you use, so the `Order` class has just the `Id`.

## How Data Subscriptions Work

There are some important facts that you need to know to use this feature correctly.

* Documents that match a pre-defined criteria are sent in batches from the server to the client.
* The client sends an acknowledgment to the server once it is done with processing the batch.
* The server keeps track of the latest document that was acknowledged by the client, so that processing can be continued from the latest acknowledged position if it was paused or interrupted.

## Great job! Next stop: Clusters!

Congratulations! Now you know some advanced features of RavenDB. In the next Unit we will start to work with clusters.
