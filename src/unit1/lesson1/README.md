# Unit 1, Lesson 1 - Getting Started

Working with databases does not have to be boring. RavenDB makes it easy!

Gone are the days thinking about how to accommodate your data in rows and 
columns. 

Do you already know RavenDB? Great! Prepare to learn some new tricks in this Bootcamp.

Let's start simple. 

In this lesson, you will learn how to install and start using RavenDB on your computer.

## Getting RavenDB up and Running

Let's assume that you are a developer who wants RavenDB running on your computer. 

For production scenarios, I recommend you to check other online resources.

### Exercise: Running on the Live Demo Instance

Don’t want to download bits and bytes? No problem! Point your browser to our public 
demo at <http://live-test.ravendb.net>.

Feel free to use our live demo for quick checks and verifications. But it's not recommended 
to use it for anything more serious. All data in the live instance is 
public! There are no guarantees about availability.

### Exercise: Running on Docker

If you have Docker installed, run the following command:

```
docker run -d --name ravendb -p 8080:8080 -p 38888:38888 -e RAVEN_Setup_Mode=None -e RAVEN_License_Eula_Accepted=true -v ravendb-data:/var/lib/ravendb/data -v ravendb-config:/etc/ravendb ravendb/ravendb
```

Docker will now get the latest RavenDB version and spin up a new container to
host it. Then open the Studio at <http://localhost:8080>.

What the options do:

* `-p 8080:8080` makes the Studio and the HTTP API available on your machine. `-p 38888:38888`
  does the same for RavenDB's TCP port, which some features use (for example, data
  subscriptions in Unit 3).
* `RAVEN_Setup_Mode=None` skips the setup wizard and runs the server unsecured,
  without any authentication. That's fine for learning on your own machine, but never
  do it in production.
* `RAVEN_License_Eula_Accepted=true` accepts the license agreement, so you are not
  asked about it in the Studio.
* The two `-v` options store your databases and server settings in named Docker
  volumes, so they survive when you remove and recreate the container.

Use `docker stop ravendb` and `docker start ravendb` to stop and start the server later.

> If you run the container without `RAVEN_Setup_Mode=None`, the Studio opens the setup
> wizard. In that case, choose the unsecured setup and change the IP address to `0.0.0.0`.
> The default, `127.0.0.1`, only listens inside the container, so after the wizard
> restarts the server, the Studio is no longer reachable from your browser.

You can learn a lot about how RavenDB works on Docker following the [official documentation](https://docs.ravendb.net/start/containers/general-guide).

### Exercise: Running on Windows, Linux or MacOS

If you want to set up RavenDB on Windows, Linux, or MacOS, you will need to download 
it from <http://ravendb.net/download>. Make sure you are selecting the right 
distribution for your platform. You will get a compressed file that you can extract to 
a folder of your preference.

Now run the `./run.ps1` (or `./run.sh` depending on your operational system) located in RavenDB folder. This will start 
a console application in interactive mode inside a console application. The script
 will open your browser and start the RavenDB Management Studio.

Pay attention to an error that might occur on a Windows 10 versions - `script execution is disabled on this system` while running - `./run.ps1` command 
To address this issue  open `PowerShell` with an administrator privilege and simply execute the given command.

```
Set-ExecutionPolicy -ExecutionPolicy Unrestricted
```

The RavenDB wizard will determine the right address for you. Let's assume in this tutorial it is `http://localhost:8080`.

Running RavenDB for the first time, you will need to do a little setup. Just
need to answer the questions. More information is available in the [official documentation](https://docs.ravendb.net/start/getting-started)

## Getting a Free Developer License

Without a license, RavenDB runs under the AGPLv3 license with some restrictions. Among others,
the server uses at most 3 CPU cores and 6 GB of RAM, you can't build a cluster, you can keep at
most 2 revisions of a document, and the Studio is only available for a limited time.

The free Developer license removes these restrictions on your development machine (it's not for
production use). You will need it for Unit 4 (clusters), and because of the Studio time limit,
it's a good idea to get it now:

1.  Request a license at <https://ravendb.net/download> (select the free `Developer` license). You will receive a license key.
2.  In the Studio, click the notifications (bell) icon in the top right and find the
    `Your server is running without a license` notification. Click `Register`.
3.  Paste your license key and click `Submit`.

If you set up RavenDB with the setup wizard, you can also enter the license there.

## Your First Database

When you open the RavenDB Management Studio, you see the server dashboard.

![Fig 1](media/d1ff71a639f63e04488b56706a91f423.png)

### Exercise: Creating a Database

To create your first database:

1.  Select the `Databases` option in the left panel (in the `Server` section).

2.  Click on the `New database` button.

3.  Type a name for the new database (we recommend Northwind for this lesson)

4.  Click on the `Quick Create` button (you can keep the default settings for everything else)

Congratulations! You just created your first RavenDB database.

But it's empty.

![Fig 2](media/3f7ec9fbf9d626ebbe905e7a589e81ed.png)

### Exercise: Loading Sample Data

Let’s load some sample data into our database.

1.  Select `Databases` on the left panel
2.  In the right panel, click on the name of the database you just created (that
   is empty for a while)
3.  In the left panel, click on `Tasks`, and then `Create Sample Data`

![Fig 3](media/26de5d4d9b2cf6a0f8867677aa776b45.png)

4.  Click on the `Create sample data` button

> The Northwind database is the sample database that came with SQL Server;
> it has been used for decades as the sample database in the Microsoft
> community. We chose this database as our sample data because you will be familiar with its relational format.

Going to the `Documents` section (left panel), you will see that we created a
lot of documents for you.

![Fig 4](media/3f24692d124b788b08cb11e49d8fb66f.png)

## Exploring the Database

We just launched RavenDB in interactive mode, created our first
database, and loaded some sample data. But it looks remarkably similar to
what you see in a relational database. 

The data is shown in a grid, with the collections on the left. Collections group similar documents together.

If you click on any *record*, you will begin to see the NoSQL magic!

![Fig 5](media/4bcc55018cd05b354a0d98c3ce7bcfb7.png)

All RavenDB data is stored as JSON.

## Understanding the `Document` Concept

Using the search box at the top of the Studio (or press `Ctrl + K`), find and open
the document `orders/101-A`.

```json
{
    "Company": "companies/86-A",
    "Employee": "employees/4-A",
    "Freight": 0.78,
    "Lines": [
        {
            "Discount": 0.15,
            "PricePerUnit": 14.4,
            "Product": "products/1-A",
            "ProductName": "Chai",
            "Quantity": 15
        },
        {
            "Discount": 0,
            "PricePerUnit": 7.2,
            "Product": "products/23-A",
            "ProductName": "Tunnbröd",
            "Quantity": 25
        }
    ],
    "OrderedAt": "1996-11-07T00:00:00.0000000",
    "RequireAt": "1996-12-05T00:00:00.0000000",
    "ShipTo": {
        "City": "Stuttgart",
        "Country": "Germany",
        "Line1": "Adenauerallee 900",
        "Line2": null,
        "Location": {
            "Latitude": 48.7794494,
            "Longitude": 9.1852878
        },
        "PostalCode": "70563",
        "Region": null
    },
    "ShipVia": "shippers/2-A",
    "ShippedAt": "1996-11-15T00:00:00.0000000",
    "@metadata": {
        "@collection": "Orders",
        "@flags": "HasRevisions"
    }
}
```
It is very different from what we're used to in relational databases.

>   A document is a self-describing, hierarchical tree data structure which
>   can consist of maps, collections, and scalar values.

RavenDB database stores documents, which are plain JSON
formatted data. We can aggregate related information into a common object,
as in the case of the `ShipTo` property which has all the shipping information.

In a Document Database documents are organized in collections.

## Understanding the `Collection` Concept

Collections provide a good way to establish a level of organization. For
example, documents holding customer data are very different from documents
holding product information, and you want to talk about groups of them. RavenDB
allows for a document to be stamped with a string value that will be evidence of
its type (like "Customers" and "Products").

Documents that are in the same collection can have a completely
different structures. Because RavenDB is schemaless, this is fine.

## Exercise: Exploring the Northwind Collections

1.  Open the RavenDB Management Studio at <http://localhost:8080>
2.  Open the Northwind Database
3.  In the `Documents` section, explore all the collections.

The user interface is pretty simple. We strongly recommend you to try to create your own documents, edit them, and so on.
You can create another database and load the sample data if you want.

## Lesson Complete

If you are just getting started with document databases and want to learn more about
document modeling, we recommend you to watch [Ayende’s talk](https://www.youtube.com/watch?v=FY0BiZaJwL4).

**Let's move onto** [Lesson 2](../lesson2/README.md) **and start querying.**
