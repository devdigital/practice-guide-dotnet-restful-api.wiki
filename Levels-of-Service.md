Leonard Richardson described levels of service maturity that define how 'web friendly' a service is, based on URIs, HTTP, and hypermedia. This is referred to as the [Richardson Maturity Model](http://www.crummy.com/writing/speaking/2008-QCon/act3.html).

#### Level Zero Services

The most basic services (level zero) have a single URI and use a single HTTP method (typically POST). Most WS-* based services are level zero services.

#### Level One Services

Level one services also use a single HTTP method (typically GET), but have many URIs, each representing a logical resource. Because only a single HTTP method is used, it's possible to make changes on the server through the GET verb, which should not have side effects.

#### Level Two Services

The next level of service (level two) hosts many URI addressable resources, and uses many HTTP verbs (e.g. GET, POST, PUT, DELETE) to offer CRUD functionality and HTTP status codes to coordinate interactions. This is the minimum level of service you should aim for when creating a RESTful API, and is the most common level of service when starting with a framework such as Microsoft's Web API.

#### Level Three Services

The most web-aware level of service (level three) adds hypermedia as the engine of application state (HATEOAS). This means that the representations of resources contain URI links to other resources in which consuming clients of the service may be interested. This offers a further level of decoupling between the clients and the API server, as clients are told the location of resources by the service, rather than having to have explict knowledge of them.

[Web API](http://www.asp.net/web-api) allows us to focus on developing *level two services or above*.