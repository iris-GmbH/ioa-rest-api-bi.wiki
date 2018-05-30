# Using IRMA onAir REST-API with Microsoft Power BI Desktop

This tutorial is about using the REST-API for retrieval of Automatic Passenger Counting Data together with Power BI Desktop from Microsoft. Connecting to the REST-API allows you to pull actual Stops data from your fleet into the Power BI backend. The Stops data is consisting of geolocations, time information and of course APC data as the number of passengers boarded and alighted.

# Prerequisites

## Power BI Desktop

Loading data into Power BI Desktop requires the latest version of the software, which is available as [free download](https://powerbi.microsoft.com/en-us/downloads/) at the website of Microsoft. As the time of writing the version is 2.58 (May 2018).

## REST-API

When working with the IRMA onAir REST-API you need to make sure you have the following information at hand.

1. Your API credentials consisting of **username and password**, originally provided by your iris project manager
2. You will need the **unique operator identifier** that was specified during project setup
3. You will need to know at least one **unique vehicle identifier** from the fleet.

It is recommended to use the latest REST-API version available. This tutorial uses the version v1.6. For further details please have a look at the [API reference documentation](https://www.irmaonair.com/docs/).

# Loading and Shaping Data

The APC data is loaded into Power BI using the _Web_ import module reachable at the _Get Data_ ribbon. When the data source is setup correctly, you will need to shape the data using the built-in Query Editor. The original data source will not be affected by the changes you make, only the particular view you are working with. Shaping the data means **setting data types**, **removing unnecessary data** and **renaming tables and columns**. The following sections describe these steps in detail.

At first please open the _Web_ dialog to setup the data source.

![Get Data](https://github.com/iris-GmbH/ioa-rest-api-bi/blob/master/img/get-data.jpg)

It is required to open the _Advanced_ mode of the dialog, especially for entering credentials and content-type. At first you are going to enter the URL. Please copy the sample URL from below and replace _demoOperator_ by the unique operator identifier that was specified for your project. A valid URL also requires a unique vehicle identifier and an operation date reflecting the calendar day for which data shall be retrieved. Please replace both values by the ones specified for your project.
```sh
https://api.irmaonair.com/services/REST/apc/v1/r6/stops/demoOperator?vehicleId=demoVeh&opdate=2018-04-02
```

Please put your URL into the _URL parts_ text fields of the _From Web_ dialog. For readability reasons the URL is split into several parts in the tutorial.

![Get Data](https://github.com/iris-GmbH/ioa-rest-api-bi/blob/master/img/datasource-setup.jpg)

### HTTP Request Headers

For handling authorization and selecting XML as desired data format, there are two parameters that need to be taken care of.

1. Data format: Add a new parameter in the section _HTTP request header parameters (optional)_ and choose _Accept_ from the predefined list on the left. Type _application/xml_ as value into the other field.
2. Authorization: Please generate a base64 authorization code using your username and password. Here is a [link to a website](https://www.blitter.se/utils/basic-authentication-header-generator/) doing this job for you. You just need to copy the basic authentication header back to Power BI into a new Request parameter field. The type of parameter is _Authorization_ and can be selected from the predefined list as well.

Once all settings for the data source are done, hit the _OK_ button to proceed. If you receive an HTTP 404 error message (Not Found), then there is propably no data available for the operation date that was put into the request.

### Shaping the data

When the datasource was set up correctly, you are asked to load the data into Power BI. But before confirming, the view on the data has to adjusted. This is because the underlying XML structure of the datasiurce will be ampped to a flat table structure. This requires a few clicks, mainly because XML has a hierarchical structure that does not natively map to table structures.

Please select _Edit_ instead of loading the data.
![Get Data](https://github.com/iris-GmbH/ioa-rest-api-bi/blob/master/img/load.JPG)

At this time there are only three different columns available which correspond to the three XML values of the outer XML structure of the source file.

#### Expanding columns

By expanding the third column _VEHICLES_, you will be able to extract the next layer of XML fields and map them to table columns. The expansion button is located on the right side of the column name, please have a look at the red circle. 

![Get Data](https://github.com/iris-GmbH/ioa-rest-api-bi/blob/master/img/load-stage-1.jpg)

You need to confirm that all available columns shall be expanded.

![Get Data](https://github.com/iris-GmbH/ioa-rest-api-bi/blob/master/img/load-stage-2.jpg)

The column name has changed from _VEHICLES_ to _VEHICLES.VEHICLE_, which means the vehicle records are still wrapped within the underlying XML structure. Therfore the column has to be expanded another time.

![Get Data](https://github.com/iris-GmbH/ioa-rest-api-bi/blob/master/img/load-stage-3.jpg)

This time you are asked to confirm that a few new columns are added to the table. 

![Get Data](https://github.com/iris-GmbH/ioa-rest-api-bi/blob/master/img/load-stage-4.jpg)

These fields are
- operator
- time
- stops
- vehicleId

The fields operator, time and vehicleId contain actual values from the datasource. Only the stops column is another abstraction of a list structure, which needs to be expanded, too.

![Get Data](https://github.com/iris-GmbH/ioa-rest-api-bi/blob/master/img/load-stage-5.jpg)

Please confirm to expand stops column.

![Get Data](https://github.com/iris-GmbH/ioa-rest-api-bi/blob/master/img/load-stage-6.jpg)

The column name has changed from _STOPS_ to _STOPS.STOP_

Another expansion of the _STOPS.STOP_ column will reveal all other missing columns.

![Get Data](https://github.com/iris-GmbH/ioa-rest-api-bi/blob/master/img/load-stage-7.jpg)

Please confirm to expand the column.

![Get Data](https://github.com/iris-GmbH/ioa-rest-api-bi/blob/master/img/load-stage-8.jpg)

Please repeat the procedure of expanding columns for the columns containing the APC data and all other columns where you still see the little expansion button. At the end all columns have to be expanded to work with the full variety of data provided by the IRMA onAir REST-API.

### Check all datatypes

As of now most of the job is done already. A preview of the data was loaded into the table. The last things that needs to be done here is to check all the datatypes, because not in every case Power BI chose the right datatype for each of the columns. The datatype can be changed by right-clicking on the column name, then hit _Change Type_ and select the correct datatype for that specific column. For example all columns containing timestamps, shall be converted to _Date/Time/Timezone_ datatype.

![Get Data](https://github.com/iris-GmbH/ioa-rest-api-bi/blob/master/img/datatypes.jpg)

Here is a full list about how the columns are mapped to Power BI datatypes. This is important due to the fact the the values shall be treated in the right way by Power BI. When decimals or integer values are falsely detected as text, then the building of new reports is very limited.

| Table         | Power Bi Datatype |
| ------------- |:-------------:|
| timestamp | _Date/Time/Timezone_ |
| version | _Text_      |
| VEHICLES.VEHICLE.operator | _Text_ |
| VEHICLES.VEHICLE.time | _Date/Time/Timezone_  |
| VEHICLES.VEHICLE.stops.stop.type | _Decimal Number_ |
| VEHICLES.VEHICLE.stops.stop.timeStart | _Date/Time/Timezone_ |
| VEHICLES.VEHICLE.stops.stop.timeStop | _Date/Time/Timezone_ |
| VEHICLES.VEHICLE.stops.stop.lon | _Text_ |
| VEHICLES.VEHICLE.stops.stop.lat | _Text_ |
| VEHICLES.VEHICLE.stops.stop.id | _Text_ |
| VEHICLES.VEHICLE.stops.stop.VehicleId | _Text_ |
| VEHICLES.VEHICLE.stops.stop.apcData.apc.door | _Decimal Number_ |
| VEHICLES.VEHICLE.stops.stop.apcData.apc.catId | _Decimal Number_ |
| VEHICLES.VEHICLE.stops.stop.apcData.apc.in | _Decimal Number_ |
| VEHICLES.VEHICLE.stops.stop.apcData.apc.out | _Decimal Number_ |

### Remove unnecessary columns

The remaining column _VEHICLES.VEHICLE.stops.stop.apcData.Element:Text_ can be removed as it does not contain useful information for the Reporting. Removing columns is done by right-clicking on the column name and selecting _Remove_.

![Get Data](https://github.com/iris-GmbH/ioa-rest-api-bi/blob/master/img/remove-column.jpg)

When all shaping is done, the changes are applied by hitting the _Close & Apply_ button, located at the very left top of the window.

![Get Data](https://github.com/iris-GmbH/ioa-rest-api-bi/blob/master/img/close.jpg)

# Build a Report

At this time the data is ready for building any kind of reports. This is where our expertise ends, but here is short preview of a stacked chart showing the departures (y-axis) together with the number of boardings (x-axis).

![Get Data](https://github.com/iris-GmbH/ioa-rest-api-bi/blob/master/img/report.JPG)