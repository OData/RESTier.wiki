##  Chained Injection
[Chained Injection](http://odata.github.io/RESTier/#04-02-Api-Service) was designed to create dependencies in the injected services, so services can follow their way down a chain.

This is unnecessary though, as ServiceCollection by default [is backed by a List<T>](https://github.com/aspnet/Extensions/blob/master/src/DependencyInjection/DI/src/ServiceCollection.cs#L14). So by simply looping through all Services of a given type, you can achieve the same goal without the added complexity.

