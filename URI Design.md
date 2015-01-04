#### Favour Nouns over Verbs

As HTTP offers HTTP methods (or *verbs*) within an HTTP request, a client already has a mechanism available for specifying the action that they wish to take on a resource. Therefore, your URIs should not contain verbs, but rather the nouns that describe the resource that the client will take action on:

**Avoid**
```
/getUser
/deleteUser
```

**Recommended**
```
/users/:username
Use the GET or DELETE HTTP verb within the request to specify the action
```

#### Favour Plurals over Singular

You should use plurals to represent a collection of resources. Clients can perform actions against a specific resource using an additional resource identifier.

**Avoid**
```
/user
/user/:username
```

**Recommended**
```
/users
/users/:username
```

#### Favour lowercase

Although paths within URLs are case-sensitive, you should favour lowercase rather than uppercase or PascalCase:

**Avoid**
```
/Users
/USERS
```

**Recommended**
```
/users
```

#### Favour Hyphens to Separate Path Words

TODO

**Avoid**
```
/orders/:orderid/order_lines
/orders/:orderid/orderLines
```

**Recommended**
```
/orders/:orderid/order-lines
```

#### Use Forward Slashes For Relationships

TODO

#### Do Not Use Trailing Forward Slashes

TODO

#### Do Not Use File Extensions

TODO

#### Keep them Clean

You should aim for clean, succient, descriptive URIs that are instinctive to any clients using your API. For example:

```
/users
Retrieve a collection of users.
```

#### Do Not Expose Your Implementation

Take a design led approach rather than an implementation led approach when determining your URIs. In other words, the URIs should be implementation agnostic, and your implementation should not leak through and be exposed in your URIs. In other words, your URIs should not be a leaky abstraction.

**Avoid**
```
/users?ForeName=john&orderby=UpdatedDate
```

Here, *ForeName* and *UpdatedDate* refer to database table columns, and the client is free to sort by any database column. Exposing implementation details like this in your URIs makes it very difficult to change your implementation (e.g. rename a table column) without breaking your clients.

**Recommended**
```
/users?forename=john&sort=update-date
```

Here, forename and sort are design led, and the range of possible domain values for the sort parameter are limited and documented in the API. The URI is implementation agnostic. It may be using a relational database, or it may be using another form of persistence, e.g. a document database. Changing the implementation won't affect the URI, thus making the URI 'cool'.

#### Use SSL Always

No exceptions.

TODO

#### Host Your API Using a Subdomain or API Path

TODO

```
https://www.mydomain.com/api/users
```

OR

```
https://api.mydomain.com/users
```
