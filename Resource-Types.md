There are four types of resource that you can expose via a web API:

#### Document Resource

Represents a single instance of an object or entity:

```
/users/john
/users/john/orders/{orderId}
```

#### Collection Resource

Representation a collection of objects or entities:

```
/users
/users/john/orders
```

#### Store Resource

Represents a collection, but one that is managed by the client. The server will never generate a new document resource within a store - this is always determined by the client:

```
/users/john/favourites
```

#### Controller Resource

Used for verbs that cannot be easily mapped to one of the HTTP methods, for example an action that isn't a typical CRUD operation on a resource:

```
/documents/{documentId}/read
/video/{videoId}/star
```