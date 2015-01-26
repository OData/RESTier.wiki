Welcome to the RESTier wiki!

### ***The document site has moved to http://odata.github.io/RESTier/***

RESTier now is still a ***preview*** version; all kinds of feedback are warmly welcome.

### Brief Introduction
RESTier is a RESTful API development framework for building standardized, [OData V4](http://www.odata.org/documentation/odata-version-4-0/) based REST services on .NET. It can be seen as a middle-ware on top of Web API OData. RESTier combines the convenience and simplicity of [WCF Data Services](http://msdn.microsoft.com/en-us/library/cc668792%28v=vs.110%29.aspx) alongside the flexibility and extensibility of [Web API OData](http://www.asp.net/web-api/overview/odata-support-in-aspnet-web-api/odata-v4/create-an-odata-v4-endpoint).

RESTier can be easily installed by running the following command in the [Package Manager Console](http://docs.nuget.org/docs/start-here/using-the-package-manager-console):
```
PM> Install-Package Microsoft.Restier -Pre 
```
Or you can get it directly from [nuget.org](http://www.nuget.org/packages/Microsoft.Restier/0.1.0-pre).

### Document and Tutorials

[Samples 1: Getting started - basic](https://github.com/OData/RESTier/wiki/%5BSamples-1%5D-Getting-started---basic)
provides a foundation for setting up RESTier to build an OData V4 RESTful service in minutes. The sample is built against the [Northwind sample database](http://msdn.microsoft.com/en-us/library/8b6y4c7s.aspx).

[Samples 2: Getting started - advanced](https://github.com/OData/RESTier/wiki/%5BSamples-2%5D-Getting-started---advanced)
extends the basic tutorial with more advance scenarios showing you how to: 
- Enable complex features by falling back to Web API OData.
- Add rich business logic to the RESTfull service.

[Samples 3: How to enable multiple controllers](https://github.com/OData/RESTier/wiki/%5BSamples-3%5D-How-to-enable-multiple-controllers)
shows you how to use multiple controllers in RESTier.

[Samples4: How to add OData operations](https://github.com/OData/RESTier/wiki/%5BSamples-4%5D-How-to-add-OData-operations)
demonstrates how to add functions and actions in RESTier.

[Features Supported by RESTier - Preview](https://github.com/OData/RESTier/wiki/Feature-Supported-by-RESTier---Preview)
provides a list of features that are currently supported by the preview version.

[Contribute to RESTier](https://github.com/OData/RESTier/wiki/Contribute-to-RESTier)
includes way you can participate in RESTier by reporting bugs, providing feedback, updating the documentation, or contributing to the ongoing development itself.