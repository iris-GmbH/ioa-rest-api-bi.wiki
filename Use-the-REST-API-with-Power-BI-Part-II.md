# Power BI tutorial Part II: Retrieval of large data sets

This tutorial is about the retrieval of large Automatic Passenger Counting data sets from IRMA onAir using the REST-API. The previous tutorial was showing the fundamentals, how to connect to the API and retrieve the APC data from a single vehicle and by chosing an operation date. This time the goal is do prepare a static analysis using all data available.

## Fundamentals

The REST-API provides Automatic Passenger Counting data on a per operation date basis. To gather data for a specific time range, it is required to loop over the given time range and execute one API call per operation date. The data will be put into one large table. The following sections show you how do acheive this goal.

## Write a Connect function

At first the API connect will be encapsulated as Power BI function with operation date as parameter. When calling the function throughout the loop, the current operation date will be passed to the new function to retrieve the APC data from that day.

To create the function you can start with a blank query by selecting _blank query_ from the _New Source_ ribbon.

![Blank Query](https://github.com/iris-GmbH/ioa-rest-api-bi/blob/master/img/blankquery.jpg)

Please examine the following query written in the Power BI query language _M_. You will need to adapt the URL to call the REST-API according to your definitions of the **unique operator identifier** and **API access credentials**.

```sh
= (opdate as text) =>
    let
        Source = Xml.Tables(Web.Contents("https://api.irmaonair.com/
        services/REST/apc/v1/r6/stops/demoOperator?&opdate="&opdate&"",
        [Headers=[Accept="application/xml", 
        Authorization="Basic someBase64String"]]))
    in
        Source
```

To be continued soon...