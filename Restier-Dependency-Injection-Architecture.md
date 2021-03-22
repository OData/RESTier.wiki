## Background
Previously, the MapRestier() function combined route mapping and service registration, which allowed Restier to confirm to OData's per-route DI container design. 

Recently, we broke apart DI registration and Route mapping to make the experience feel more like ASP.NET Core, which in theory was supposed to help manage the migration to that platform in the future.

That was done without a full understanding of OData's Dependency Injection architecture. Essentially, every time you call `HttpConfiguration.MapODataServiceRoute()`, the entire OData stack is dumped into a container specifically for that route. We expected Core services to be registered just once, and per-route services would be isolated to ONLY services that were unique to that route, but that is just not the case.

So with the changes we made previously, when you added multiple APIs to the container, those APIs were made available on EVERY route, and OData had no idea which API or EdmModel to use. This happened partially because OData's DI architecture does not pass the RouteName a container is being built for when a new Container is requested, so there was no way for us to get the right Services to the right Container at the right time.

## Design Changes Coming in RC6
We have designed our own OData registration system that allows the container-building process to be Route-aware. This allows the `RestierContainerBuilder` to return a ServiceProvider built specifically for that Route, which is not polluted with things required for other routes, and will be a much cleaner setup than prior iterations. There is still more work to do to make this process memory-efficient, but that will require down-level changes in the OData stack before we can implement them.

- `HttpConfiguration.UseRestier()` now passes a `RestierContainerBuilder` instance instead of an `IServiceCollection` instance. That process will allow you to add APIs independently, and specify the services required for those APIs individually.
- Internally, when you call `HttpConfiguration.MapRestier()`, we will now pass in a new RestierRouteBuilder, which allows you to register multiple Restier Routes, and maps previously-registered Apis and Services to their proper Route.
- The ModelBuilder will now execute model generation *once* at startup, to streamline the processing pipeline. You will still be able to update models on the fly, but it will require replacing the model instance inside the DI container at runtime.
