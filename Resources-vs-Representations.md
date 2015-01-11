#### Resource

A *resource* is anything that has a URI - this doesn't necessarily mean a file residing on the server, but can be any conceptual mapping to one or more entities. 

In the context of a web API, a resource is likely to be one or more entities that are within the domain of the API, e.g. customers, orders, order lines etc, or it could be binary data such as audio or video information.

Note that the term entity here is the general definition - a resource doesn't necessarily have to be mapped to a entity in the context of domain driven design, e.g. one that is persisted in a data store, represented as it's own relation in a relational database.

#### Resource Representation

A resource can be represented in many different ways, which is what differentiates a resource from a resource *representation*. For example, an API may return a customer resource represented as JSON, or as XML, or as HTML, or any number of different formats.