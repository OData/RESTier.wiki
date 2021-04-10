DRAFT

### ## New structure for handing Operations
- Consider changing the name of "Bound" functions to "Attached" functions. Functions can be attached to specific EntitySets or Entities, or they can reside on the root of the service.
- Pros:
  - Separates the concept of where functions live from front-end programming concepts like "data-binding".
- Cons:
  - People may be used to the existing concept.

- Consider having separate attributes for "root" 
