First of all, we would like to emphasize that one of the fascinating features of RESTier is that you only need to use **ONE Controller** inheriting from *ODataDomainController<DbDomain>* to bootstrap an OData service. But we got some feedback from our early customers that for reasons such as separating logic for different entity sets, there may still be a need for multiple controllers. So in RESTier, you can choose to use ONE to MANY controllers. The behavior defined in specific controllers will overwrite the default behavior of the the "one controller".

### Code Samples
Here we assume that you are familiar with the basic implementation of RESTier; if not, please refer to the [basic tutorials](https://github.com/OData/RESTier/wiki/Getting-started---Basic-Tutorial).

Below is the default one controller
```csharp
    public class NorthwindController :ODataDomainController<NorthwindDomain>
    {
        private NorthwindContext DbContext
        {
            get
            {
                return Domain.Context;
            }
        }
    }
```

Below is a specific controller for entity set *Regions*. This is exactly the same with pure Web API OData except the first line of adding `private readonly NorthwindContext _context = new NorthwindContext();`.
```csharp
    public class RegionsController : ODataController
    {
        private readonly NorthwindContext _context = new NorthwindContext();

        [EnableQuery]
        public IQueryable<Region> Get()
        {
            return _context.Regions;
        }

        [EnableQuery]
        public SingleResult<Region> Get(int key)
        {
            var result = customerFucntion(); // Fake user logic
            return result ;
        }
    }
```

Then for entity sets with no controllers specified, they will be routed to `NorthwindController` and corresponding method. And for entity set with controllers specified, here in the sample *Regions*, the `Get` and `Get(int key)` method in the `RegionsController` will override the default behaviors.
