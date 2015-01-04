In the current version, RESTier doesn't natively support OData operations (function and action) because current version depends on Entity Framework which has no such concept. But we provide a way to extend the model built and make it possible for users to add OData operations in their OData services.

The very basic idea is to allow user to extend the `Edm Model` to add actions and functions. 

### Code Sample
Here we assume that you are familiar with the very basic use of RESTier, if not, please refer to the basic tutorials.

Add the convention method `OnModelExtending` in `NorthwindDomain`
```csharp
    using Microsoft.OData.Edm;
    using Microsoft.OData.Edm.Library;

    public class NorthwindDomain : DbDomain<NorthwindContext>
    {
        public NorthwindContext Context { get { return DbContext; } }

        protected EdmModel OnModelExtending(EdmModel model)
        {
            var ns = model.DeclaredNamespaces.First();
            var product = model.FindDeclaredType(ns + "." + "Product");
            var products = EdmCoreModel.GetCollection(product.GetEdmTypeReference(isNullable: false));
            var mostExpensive = new EdmFunction(ns, "MostExpensive",
                EdmCoreModel.Instance.GetPrimitive(EdmPrimitiveTypeKind.Double, isNullable: false), isBound: true,
                entitySetPathExpression: null, isComposable: false);
            mostExpensive.AddParameter("bindingParameter", products);
            model.AddElement(mostExpensive);
            return model;
        }
     }
```

Then in the `NorthwindController`, add the code below
```csharp
    public class NorthwindController :ODataDomainController<NorthwindDomain>
    {
        // other code

        [HttpGet]
        [ODataRoute("Products/Microsoft.Restier.Samples.Northwind.Models.MostExpensive")]
        public IHttpActionResult MostExpensive()
        {
            var product = DbContext.Products.Max(p => p.UnitPrice);
            return Ok(product);
        }
     }
```

Then you successfully support function `MostExpensive` bounded to Products in your OData service.

### In the future
Working directly on `Edm Model` can be a little tricky but with more flexibility. We are planning to improve the support for OData operations in the coming release with a more user-friendly way. 