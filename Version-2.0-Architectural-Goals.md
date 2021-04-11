DRAFT

# Goal
**To build a modern, streamlined framework for implementing secure, scalable, and queryable APIs.** 

This framework will:
 - Leverage the power and familiarity of OData maintain compatibility with existing .NET API Deployments.
 - Turn Restier into a SimpleMessageBus-like pipeline for processing incoming and outgoing entities over HTTP.
 - Run natively on .NET 5.0 and later.

# Focus Areas
Version 2.0 will leverage the knowledge gained over the last 5 years to modernize the architecture in a number of ways. Here are some of the areas we'll be focusing on:

## Pipeline
If you think about what Restier is really trying to accomplish, it's a pipeline that validates and transforms entities that are flowing over a pipeline that starts and ends with HTTP. Those entities may go to other systems in between, like an Entity Framework database... but ultimately you put an entity in the pipe, it's changed as it moves through the pipe, and you get the final version out the other end.

In v1, this pipeline is fixed to operate one way. You can replace this way by injecting a different handler, but with the right architecture, this is not necessary. PipelineLifecycle handlers, injected in a given order, could control the pipeline lifecycle. Each handler would then loop through sets of Entity handlers to handle processes like building models, validating entities, and firing pre- and post-processing events.

### Issues To Address

- Authorization only handles access to EntitySets by default. The user needs to be able to define rules that control access to individual Entities.
- Nesting handlers is a sub-optimal way to handle processing pipelines. Process should pull multiple handlers conforming to the same interface from the DI container and execute them in the order they were registered.
- There are levels of the pipeline that are more complicated than they need to be.
- Consider changing the name of "Bound" functions to "Attached" functions. Functions can be attached to specific EntitySets or Entities, or they can reside on the root of the service.
  - **Pros:**
    - Separates the concept of where functions live from front-end programming concepts like "data-binding".
  - **Cons:**
    - People may be used to the existing concept.

- Consider having separate attributes for "root" Operations vs Attached Operations.
  - **Pros:**
    - More predictability on which properties need to be populated to meet end user expectations.
    - Fewer permutations on property assignment that lead to failure.
  - **Cons:**
    - Increases internal complexity looking for multiple attributes
    - Breaks people's code.

## Dependency Injection
Restier was designed at a time when there were about 13 different DI solutions on the market. Now, DI is a fundamental .NET concept that permeates many systems. Restier's use of DI needs to be overhauled so it is a good citizen to apps it is installed in.

### Issues To Address
- Hopefully [resolve this issue about DI container hierarchies](https://github.com/OData/WebApi/issues/2442) for OData 8.0.
- Implement Container hierarchies in Restier
- Simplify services that don't require state so that as many as possible can be application-wide services.

## Reflection

### Issues To Address
- Determine if caching Convention-Based lookups would improve performance.