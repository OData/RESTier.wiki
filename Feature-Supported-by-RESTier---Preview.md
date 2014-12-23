
Below are features supported in RESTier preview. We put these features into two categories : 1) for user to build basic OData services 2) make user easy to add business logic into an OData service.

### Easily build an OData V4 service

**Features directly supported** (just create one controller and all features below are automatically enabled)

 - Basic queries for metadata and top level entities.
 - System query options \$select, \$expand, \$filter, \$orderby, \$top,
  \ $skip, \$orderby, \$format.
 - Requesting related entities
 - Create, Update and Delete on top-level entities
 - Batch request

**Leverage attribute routing to fall back to Web API OData for features not directly supported by RESTier**

 - Requesting entity references with \$ref
 - Create, Update and Delete on none top-level entities
 - Modify relationships between entities.
 - etc.

**EdmModelExtender to support features currently not directly supported by RESTier.** 

 - OData function
 - OData actionc

### Rich domain logic

 - Role-based security

    You can easily set restrictions for different entity set. For example, you can make users have READ permission on some of the entity sets and INSPECT (only view it on $metadata) on others.

 - Imperative views 
   Customized entity set which are not in data model can be easily added. Currently CUD operations are not allowed on these entity sets yet.
 - Entity set filters

    With entity set filters, you can easily set filters before entity data show up. For example, you want users to see only part of Customer according to UserID, you can use entity set filters.

 - Submit logic

    With submit logic, you can customize behavior when /  after a specific operation on an entity set.
