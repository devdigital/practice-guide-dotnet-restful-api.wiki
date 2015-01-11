The HTTP verbs align well with the CRUD (Create, Read, Update, Delete) operations provided by most RESTful APIs.

| CRUD Operation | HTTP Method |
|----------------|-------------|
| Create         | POST        |
| Read           | GET         |
| Update         | PUT         |
| Delete         | DELETE      |

#### POST vs PUT

There is a misconception that the difference between POST and PUT is that POST is used for create/insert, and PUT is used for updates. However, PUT can be used for both creates and updates, and there is some ambiguity over whether POST can also be used for updates - but strictly it should only be used for inserts.

*The real difference between PUT and POST is that PUT is idempotent and POST is not.*

#### Using POST for Creates/Inserts

You can use the HTTP POST verb against a collection resource to insert a new item into the collection
For example, you may use POST to insert a new user:

```
POST /users
{
   "name": "john" 
}
```

Note that this operation is not idempotent. If we keep repeating the same request, additional users named 'john' would continue to be added to the *users* collection.

#### Using PUT for Creates/Inserts

The equivalent create using PUT would specify the URI to use for the new user, including an identifier for the user:

```
PUT /users/john
{
    ...
}
```

With PUT, if the resource doesn't exist at the specified URI, then it can be created, rather than returning an error response. If the resource does exist, then an update can occur. Note that a PUT, unlike a POST, is idempotent.

#### Using POST for updates?

It is technically possible of course to use a POST along with a document resource URI to signify an update to an existing resource:

```
POST /users/john
{
   "active": false
}
```

You may see this described in various sources as a valid mechanism for updating an existing resource, as an alternative to using PUT. 

However, although technically possible, the recommendation here is that a POST isn't a semantically correct verb to use, as the verb 'POST' describes adding/inserting/creating, rather than overwriting. Using POST in this way is idempotent, and POST is not intended to be idempotent. This use case would blur the distinction between POST and PUT.

#### Using PUTs Against Collection Resources
 
Whilst performing a POST against a collection will continue creating resources in that collection, a PUT against a collection would replace the entire collection:

```
PUT /users
{
   "users": [ ... ]
}
```

Note that although these operations can be supported by your API, you may choose in your design not to support them all. 

For example, you may choose the recommendation to restrict POST to just creations. Therefore, if you attempt to POST against an existing resource, you may choose to return an error response, rather than updating the resource. 

Likewise, you may feel that a PUT against a collection endpoint is putting too much power into the hands of your clients, and you may choose to return an error response instead.