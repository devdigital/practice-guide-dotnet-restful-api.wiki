HTTP defines methods (also known as *verbs*) to indicate the desired action on a particular resource.

[HTTP/1.0](http://www.w3.org/Protocols/HTTP/1.0/spec.html) defined the GET, POST, and HEAD methods.

[HTTP/1.1](http://www.w3.org/Protocols/rfc2616/rfc2616.html) added the OPTIONS, PUT, DELETE, TRACE, and CONNECT methods.

[RFC 5889](http://tools.ietf.org/html/rfc5789) specified the PATCH method.

* *GET* - retrieves data
* *HEAD* - identical to GET except the response body should be omitted
* *POST* - request that the server should accept the entity enclosed in the request as a new subordinate of the web resource identified by the URI
* *PUT* - requests that the enclosed entity be stored under the supplied URI, if the resource exists it is modified, otherwise the server can create the resource with that URI
* *PATCH* - like PUT, but allows partial updates as the enclosed entity describes instructions on how a resource currently residing on the server should be modified, rather than being a complete modified replacement
* *DELETE* - deletes the specified resource
* *TRACE* - echoes back the received request so that a client can see what (if any) changes or additions have been made by intermediate servers
* *OPTIONS* - returns the HTTP methods that the server supports for the specified URI
* *CONNECT* - converts the request connection to a transparent TCP/IP tunnel, usually to facilitate SSL-encrypted communication

#### Safe Methods

Some methods are designed for information retrieval only, and are defined as *safe* in that they should not change the state of the server. They should not have any side effects. Safe methods can be cached, prefetched without any repercussions to the resource. Web crawlers also generally only use GET requests to index sites, so it's vital that any GET request to a RESTful API does not have any side effects on the resources accessed.

#### Idempotent Methods

In contrast, an idempotent method does have side effects on the resource, but what differentiates it from a non-safe, non-idempotent method is that if you call an idempotent methods once or call it N times, it has the same outcome. Idempotency is important in building a fault-tolerant API. The client can re-try idempotent methods knowing that the outcome will be the same no matter the number of retries.

Note that all safe methods are also idempotent, but not all idempotent methods are safe.

#### Cacheable Methods

A cacheable method is one that can potentially receive a cached response from an intermediary such as a proxy or gateway.

#### Method Summary

| HTTP Method | Idempotent? | Safe? | Cacheable? |
|-------------|-------------|-------|------------|
| OPTIONS     | Yes         | Yes   | No         |
| HEAD        | Yes         | Yes   | Yes        |
| GET         | Yes         | Yes   | Yes        |
| POST        | No          | No    | No         |
| PUT         | Yes         | No    | No         |
| DELETE      | Yes         | No    | No         |
| PATCH       | No          | No    | No         |

Note that PATCH is defined as neither idempotent or safe. Depending on how PATCH is implemented, it *could* be idempotent, however it may not be. For example, the entity sent in a PATCH request may define *from* and *to* values for different entity fields, therefore the effect of executing the request once will be different to N times (subsequent times would result in a failure response as the *from* value no longer exists).