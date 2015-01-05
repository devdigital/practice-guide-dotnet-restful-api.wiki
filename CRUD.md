The HTTP verbs align well with the CRUD (Create, Read, Update, Delete) operations provided by most RESTful APIs.

| CRUD Operation | HTTP Method |
|----------------|-------------|
| Create         | POST        |
| Read           | GET         |
| Update         | PUT         |
| Delete         | DELETE      |

## POST vs PUT

There is a misconception that the difference between POST and PUT is that POST is used for create/insert, and PUT is used for updates. However, PUT can be used for both creates and updates, and there is some ambiguity over whether POST can also be used for updates - but strictly it should only be used for inserts.

*The real difference between PUT and POST is that PUT is idempotent and POST is not.*

## Using PUT for Creates/Inserts

For example, you may use POST to insert a new user:

```
/users
POST
{
   "name": "john" 
}
```

Note that this operation is not idempotent. If we keep repeating the same request, additional users named 'john' would continue to be added to the *users* collection.

The equivalent create using PUT would specify the URI to use for the new user:

```
/users/john
PUT
{
   "name": "john"
}
```

With PUT, if the resource doesn't exist at the specified URI, then it can be created, rather than returning an error response. If the resource does exist, then an update can occur. Note that both of these operations are idempotent.

Performing an update with POST is possible if the URI references an already existing resource:

```
/users/john
POST
{
   "name": "paul"
}
```

Here, the resource exists and will be updated. If the resource did not exist, unlike PUT, the POST request would have an error response. This particular POST operation is idempotent, but POST in the general case is not idempotent because as we've seen, performing a POST against a collection endpoint is not idempotent.

Whilst performing a POST against a collection will continue creating resources in that collection, a PUT against a collection would replace the entire collection:

```
/users
PUT
{
   "users": [ ... ]
}
```

Note that although these operations can be supported by your API, you may choose in your design not to support them all. For example, you may choose to restrict POST to just creations. Therefore, if you attempt to POST against an existing resource, you may choose to return an error response, rather than updating the resource. 

Likewise, you may feel that a PUT against a collection endpoint is putting too much power into the hands of your clients, and you may choose to return an error response instead.