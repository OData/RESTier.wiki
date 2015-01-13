# Getting started - Basic Tutorial
RESTier is a new RESTful API development framework for building standardized OData V4 services with rich domain logic. This tutorial shows how to create a basic OData V4 endpoint using RESTier in a few minutes. Then in [part 2](https://github.com/OData/RESTier/wiki/Getting-started---Advanced-Tutorial), we will show how to add more features and rich domain logic in this sample service. We will use Northwind as the sample database and Entity Framework as the data proxy.

#### Create the Visual Studio Project
In Visual Studio, from the File menu, select _New > Project_.
Expand _Installed > Templates > Visual C# > Web_, and select the _ASP.NET Web Application_ template. Name the project “NorthwindSample”.

<img src="https://raw.githubusercontent.com/wiki/OData/restier/images/Nothwind1.png" width="600px" height="350px" align="center"  />

In the _New Project_ dialog, select _Empty_ template. Under “Add folders and core references…” click _Web API_. Click _OK_.

<img src="https://raw.githubusercontent.com/wiki/OData/restier/images/Nothwind2.png" width="600px" height="400px" align="center"  />

#### Install the RESTier Packages

To install RESTier 0.1.0-pre, run the following command in the Package Manager Console
```
PM> Install-Package Microsoft.Restier -Pre 
```

#### Generate the model class
Current version of RESTier only supports Entity Framework as Data Provider. You can choose various ways to generate the model class like code first and others supported by EF.

For this sample, we will use Entity Framework 6 Tools to automatically generate the model class from the database file. So download and install the [EF 6 tools](http://www.microsoft.com/en-in/download/details.aspx?id=40762).

First you need to [import the Northwind database file](http://msdn.microsoft.com/en-us/library/8b6y4c7s.aspx). In case that sometimes it's hard to import the Northwind, you can also directly add the [Northwind.mdf](https://github.com/OData/RESTier/blob/master/assets/data/Northwind.mdf) to the `App_Data` folder.

Then in Solution Explorer, right-click the App_Data folder. From the context menu, click _Add > Existing Item…_ and navigate to the downloaded Northwind database file.

<img src="https://raw.githubusercontent.com/wiki/OData/restier/images/Nothwind3.png" width="400px" height="300px" align="center"  />

In Solution Explorer, right-click the Models folder. From the context menu, click _Add > ADO.NET Entity Data Model_, then input the Item name “NothwindContext” and click _OK_.
 
Then in the Entity Data Model Wizard, click _Code First from database_ and click _Next_. Then choose Northwind.mdf in _Which data connection should your application to connect to the database_ and click _Next_. 

<img src="https://raw.githubusercontent.com/wiki/OData/restier/images/Nothwind4.png" width="500px" height="400px" align="center"  />

And choose "Tables" in the coming Entity Data Model Wizard and click _Finish_. 

<img src="https://raw.githubusercontent.com/wiki/OData/restier/images/Nothwind5.png" width="400px" height="320px" align="center"  />

<img src="https://raw.githubusercontent.com/wiki/OData/restier/images/Nothwind6.png" width="400px" height="350px" align="center"  />

And now when you check the Models folder in Solution Explorer, you can see all model classes are automatically generated.

<img src="https://raw.githubusercontent.com/wiki/OData/restier/images/Nothwind7.png" width="400px" height="500px" align="center"  />

#### Create the Controller
In Solution Explorer, right-click the Models folder. From the context menu, click Add > Class, name the class NorthwindDomain. In the NorthwindDomain.cs, replace the code with the following.

```csharp
using Microsoft.Restier.EntityFramework;

public class NorthwindDomain : DbDomain<NorthwindContext>
{
    public NorthwindContext Context 
    { 
	    get { return DbContext; } 
	}
}
```
Then in Solution Explorer, right-click the Controllers folder. From the context menu, click Add > Controller, name the controller NorthwindController. In the NorthwindController.cs, replace the boilerplate code with the following.

```csharp
using Microsoft.Restier.WebApi;

public class NorthwindController : ODataDomainController<NorthwindDomain>
{
    private NorthwindContext DbContext
    {
        get { return Domain.Context;}
    }
}

```

#### Configure the OData Endpoint
Open the file App_Start/WebApiConfig.cs. Replace the boilerplate code with the following. 

```csharp
using Microsoft.Restier.WebApi;
using Microsoft.Restier.WebApi.Batch;

public static class WebApiConfig
{
    public static void Register(HttpConfiguration config)
    {
        config.MapHttpAttributeRoutes();
        RegisterNorthwind(config, GlobalConfiguration.DefaultServer);
        config.Routes.MapHttpRoute(
            name: "DefaultApi",
            routeTemplate: "api/{controller}/{id}",
            defaults: new { id = RouteParameter.Optional }
        );
    }
 
    public static async void RegisterNorthwind(HttpConfiguration config, HttpServer server)
    {
        await config.MapODataDomainRoute<NorthwindController>(
           "NorthwindApi", "api/Northwind",
            new ODataDomainBatchHandler(server));
    }
}

```

After these steps, you have finish bootstrapping an OData service endpoint. You can then *Run* the project and an OData service is started. Then you can start by the URL http://localhost:<ISS Express port>/api/Northwind to view all available entity sets and try with other basic OData CURD operations.