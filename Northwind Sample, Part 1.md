# Northwind Sample - Part 1

Domain Framework is a new RESTful API development framework for building standardized OData V4 services with rich domain logic. This tutorial shows how to create a basic OData V4 endpoint using Domain Framework in a few minutes. Then in [part 2](https://github.com/OData/DomainFramework/wiki/Northwind-Sample---Part-2), we will show how to add more features and rich domain logic in this sample service. We will use Northwind as the sample database and Entity Framework as the data proxy.

#### Create the Visual Studio Project
In Visual Studio, from the File menu, select _New > Project_.
Expand _Installed > Templates > Visual C# > Web_, and select the _ASP.NET Web Application_ template. Name the project “NorthwindSample”.

<img src="https://raw.githubusercontent.com/wiki/OData/DomainFramework/images/Nothwind1.png" width="600px" height="350px" align="center"  />

In the _New Project_ dialog, select _Empty_ template. Under “Add folders and core references…” click _Web API_. Click _OK_.

<img src="https://raw.githubusercontent.com/wiki/OData/DomainFramework/images/Nothwind2.png" width="600px" height="400px" align="center"  />

#### Install the WebApi OData v4 Packages
In the current preview, not all of the required packages are referenced correctly. Before you install the Domain Framework packages, you must install the Microsoft.AspNet.OData package from the Official NuGet Feed.

#### Install the Domain Framework Packages
PLEASE NOTE: that the current version is a preview, so we are shipping the NuGet package to our team's MyGet feed[MyGet](https://www.myget.org/F/df/) for the time being. You will need to add that feed to your Package Sources in order to install the bits.

First add the MyGet feed. Click _Tools_ -> _Library Package Manager_ -> _Manage NuGet Packages for Solution..._, then click _Settings_ and then click the "+" on the top right. Add the MyGet seed to _Available package sources_

<img src="https://raw.githubusercontent.com/wiki/OData/DomainFramework/images/nuget2.png" width="600px" height="400px" align="center"  />

Then search "domain" for related packages. Please make sure that you choose _Include Prerelease_ . Then click _Install_ to install all the packages

<img src="https://raw.githubusercontent.com/wiki/OData/DomainFramework/images/nuget1.png" width="600px" height="400px" align="center"  />

#### Generate the model class
Current version of Domain Framework only supports Entity Framework. You can choose various ways to generate the model class like code first and others supported by EF.

For this sample, we will use Entity Framework 6 Tools to automatically generate the model class from the database file. So download and install the EF 6 tools [here](http://www.microsoft.com/en-in/download/details.aspx?id=40762).

First you need to import the Northwind database file. (Please download the Northwind database [here](http://northwinddatabase.codeplex.com/releases/view/71634) )

In Solution Explorer, right-click the App_Data folder. From the context menu, click _Add > Existing Item…_ and navigate to the downloaded Northwind database file.

<img src="https://raw.githubusercontent.com/wiki/OData/DomainFramework/images/Nothwind3.png" width="400px" height="300px" align="center"  />

In Solution Explorer, right-click the Models folder. From the context menu, click _Add > ADO.NET Entity Data Model_, then input the Item name “NothwindContext” and click _OK_.
 
Then in the Entity Data Model Wizard, click _Code First from database_ and click _Next_. Then choose Northwind.mdf in _Which data connection should your application to connect to the database_ and click _Next_. 

<img src="https://raw.githubusercontent.com/wiki/OData/DomainFramework/images/Nothwind4.png" width="500px" height="400px" align="center"  />

And choose "Tables" in the coming Entity Data Model Wizard and click _Finish_. 

<img src="https://raw.githubusercontent.com/wiki/OData/DomainFramework/images/Nothwind5.png" width="400px" height="320px" align="center"  />

<img src="https://raw.githubusercontent.com/wiki/OData/DomainFramework/images/Nothwind6.png" width="400px" height="350px" align="center"  />

And now when you check the Models folder in Solution Explorer, you can see all model classes are automatically generated.

<img src="https://raw.githubusercontent.com/wiki/OData/DomainFramework/images/Nothwind7.png" width="400px" height="500px" align="center"  />

#### Create the Controller
In Solution Explorer, right-click the Models folder. From the context menu, click Add > Class, name the class NorthwindDomain. In the NorthwindDomain.cs, replace the code with the following.

```
public class NorthwindDomain : DbDomain<NorthwindContext>
{
    public NorthwindContext Context 
    { 
	    get { return DbContext; } 
	}
}
```
Then in Solution Explorer, right-click the Controllers folder. From the context menu, click Add > Controller, name the controller NorthwindController. In the NorthwindController.cs, replace the boilerplate code with the following.

```
public class NorthwindController : ODataDomainController<NorthwindDomain>
{
    private NorthwindContext DbContext
    {
        get { return Domain.Context;}
    }
}

```

#### Configure the OData Endpoint
Open the file App_Start/WebApiConfic.cs. Replace the boilerplate code with the following. 

```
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

After these steps, you have finish bootstrapping an OData service endpoint. You can then *Run* the project and an OData service is started. Then you can start by the URL http://localhost:31181/api/Northwind to view all available entity sets and try with other basic OData CURD operations.