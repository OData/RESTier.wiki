# Getting started - Advanced Tutorial

This is the second and advanced part of tutorial for a RESTier Sample Service based on Northwind. This part mainly focuses on how to enable rich domain logic and fill the feature gap between Web API OData and based on the previous part of [tutorial](https://github.com/OData/RESTier/wiki/Getting-started---Basic-Tutorial).

## Fallback to Web API OData
RESTier currently is still a preview release, so there are still some room to improve and features not natively supported. For example, CUD (Create, Update, Delete) are only supported for top-level entities. So we provide ways to fallback to Web API OData to fill these feature gaps.

### Attribute Routing
You can use Attribute Routing to fall back to Web API OData. Add the code below to NorthwindController.cs. 
```csharp
using Microsoft.Restier.WebApi;
using RESTierDemo.Models;
using System.Data.Entity.Infrastructure;
using System.Linq;
using System.Web.Http;
using System.Web.OData;
using System.Web.OData.Routing;


// Attribute routing to enable query on property and property value
[ODataRoute("Customers({key})/CompanyName")]
[ODataRoute("Customers({key})/CompanyName/$value")]
public string GetCustomerCompanyName([FromODataUri]string key)
{
    return DbContext.Customers.Where(c => c.CustomerID == key).Select(c => c.CompanyName).FirstOrDefault();
}

// Attribute routing to enable UPDATE on property
[HttpPut]
[ODataRoute("Products({key})/UnitPrice")]
public IHttpActionResult UpdateProductUnitPrice(int key, [FromBody]decimal price)
{
    var entity = DbContext.Products.Find(key);
    if (entity == null)
    {
        return NotFound();
    }
    entity.UnitPrice = price;

    try
    {
        DbContext.SaveChanges();
    }
    catch (DbUpdateConcurrencyException)
    {
        if (!DbContext.Products.Any(p => p.ProductID == key))
        {
            return NotFound();
        }
        else
        {
            throw;
        }
    }
    return Ok(price);
}
```
**Enabling Entity Counts**

Entity counts are not currently handled by the ODataDomainController, but you can easily implement them yourself. The example below queries the database for the count asynchronously.

```csharp
// Attribute routing to enable $count
[ODataRoute("Products/$count")]
public async Task<IHttpActionResult> GetProductsCount()
{
    return Ok(await DbContext.Products.CountAsync());
}
```

## How to Enable Rich Domain Logic

One important feature for RESTier is that it can easily enable rich domain logic based on conventions in RESTier. Be aware that the domain logic is based on conventions, so for imperative views, entity set filters and submit logic, make sure you add the `[EnableConventions]` attribute to your ODataDomainController class.

### Imperative Views
With the convention-based module, you define these using `protected` properties that return `IQueryable<T>`. For the current iteration, `T` must be an existing entity type. Imperative views are also read-only in the current iteration. For example, by adding the code below to NorthwindDomain.cs, you can easily add an entity set named CurrentOrders in both metadata and entity set containers.

```csharp
using System.Linq;
using Microsoft.Restier.Conventions;
using Microsoft.Restier.Core;
using Microsoft.Restier.EntityFramework;

[EnableConventions]
public class NorthwindDomain : DbDomain<NorthwindContext>
{
	// Other code
	
	// Imperative views
	protected IQueryable<Order> CurrentOrders
	{
	    get
	    {
	        return this.Source<Order>("Orders").Where(o => o.ShippedDate == null);
	    }
	}
	// Other code
}
```
After adding `[EnableConventions]`and imperative views of `CurrentOrders`, you can try with http://localhost:<ISS Express port>/api/Northwind/$metadata, and the result now contains

```xml
<EntityContainer>
......
	<EntitySet Name="CurrentOrders" EntityType="Microsoft.Data.Domain.Samples.Northwind.Models.Order" />
</EntityContainer>
```
And you can query on CurrentOrders http://localhost:31181/api/Northwind/CurrentOrders and get 
```
{
    "@odata.context": "http://localhost:31181/api/Northwind/$metadata#CurrentOrders",
    "value": [
        {
            "OrderID": 11008,
            "CustomerID": "ERNSH",
            "EmployeeID": 7,
            "ShipVia": 3,
            "Freight": 79.46,
            "ShipName": "Ernst Handel",
            "ShipAddress": "Kirchgasse 6",
            "ShipCity": "Graz",
            "ShipRegion": null,
            "ShipPostalCode": "8010",
            "ShipCountry": "Austria"
        },
        ...
    ]
}
```

### Entity Set Filters
With the convention-based module, these are specified using “OnFilterEntitySet” taking an `IQueryable<T>` and returning an `IQueryable<T>` where `T` is the type of the entities in the entity set. By adding the code below to NorthwindDomain.cs, all queries to Customers will only return Customers from France.

```csharp
private IQueryable<Customer> OnFilterCustomers(IQueryable<Customer> customers)
{
    return customers.Where(c => c.Country == "France");
}
```

_**Enabling Filtered Entity Counts**_

Because Entity Counts are not handled internally, the aforementioned Count method will not be passed through any filters you create. To correct this, you must modify your Count function to explicitly call the filter method. An example of this is below.

```csharp
// Attribute routing to enable $count
[ODataRoute("Customers/$count")]
public async Task<IHttpActionResult> GetCustomersCount()
{
    return Ok(await OnFilterCustomers(DbContext.Customers).CountAsync());
}
```
### Submit Logic
RESTier also can help you with your submit logic. By adding the code below to NorthwindDomain.cs, you can define what to be done when updating a Product. You can do this to all entity set with all operations (Updated, Inserted, Deleted, Updating, Inserting, Deleting) as long as you follow the naming convention OnOperationEntitySet.
```csharp
private void OnUpdatingProducts(Product product)
{
    // Logic when updating a product
}
 
private void OnInsertedProducts(Product product)
{
    // Logic after create a new product
}
```
By adding the code above, 

### Role-based Security
RESTier also allows role-based security. When you enable role-based security, the entire domain is locked down, and you need to grant specific permissions to open up pieces of it. For each grant, you must specify a permission; you can see what those are from the enumeration. You can optionally specify what securable the permission applies to and specify to which role (an arbitrary name) the permission applies to. By adding the code below to NorthiwindDomain.cs, you can grant several different permissions to different entity set. This is just an example, there are quite a lot of compositions for permissions. We will have a more detailed documentation for this and you can first try them by yourself.
```csharp
using System.Linq;
using Microsoft.Restier.Conventions;
using Microsoft.Restier.Core;
using Microsoft.Restier.EntityFramework;
using Microsoft.Restier.Security;

[EnableRoleBasedSecurity]
[Grant(DomainPermissionType.All, On = "Customers")]
[Grant(DomainPermissionType.All, On = "Products")]
[Grant(DomainPermissionType.All, On = "CurrentOrders")]
[Grant(DomainPermissionType.All, On = "Orders")]
[Grant(DomainPermissionType.All, On = "Employees")]
[Grant(DomainPermissionType.Inspect, On = "Suppliers")]
[Grant(DomainPermissionType.Read, On = "Suppliers")]

public class NorthwindDomain : DbDomain<NorthwindContext>
{
   // code 
}
```
By adding the security convention above, the security roles are as follows : 

 - You can do `All` things on *Customers*, *Products*, *CurrentOrders*, *Orders* and *Employees*. And please be noted:
 -- You must enable the permission on Orders to make CurrentOrders operable. 
 -- The `DomainPermisionType` `All` includes `Inspect` (allows inspecting the model definition) , `Create` (allows creation of a new entity in an entity set), `Read` (allows reading entities from an entity set), `Update` (allows updating entities in an entity set), `Delete` (allows deleting entities in an entity set), `Invoke` (allows invoking a function or action)
 - You can `Inspect` and `Read` on *Suppliers*
 - You have no permission for all other entity sets.