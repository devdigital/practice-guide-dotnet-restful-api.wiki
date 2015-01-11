#### Use POST to Insert a New Resource Into A Collection Resource

```
POST /documents
{
    "type": "invoice",
    ...
}
```

#### Use PUT to Insert a New Resource Into A Store Resource

```
PUT /bookmarks/my-bookmark
{
...
}
```

The difference here is that with a store resource, the client chooses the identifier (in this case 'my-bookmark'), unlike a POST against a collection resource where the server adds the resource and generates the identifier.

The PUT operation is idempotent, because if the resource already exists in the store, then it is overwritten. This isn't the case with the POST against a collection resource, where the server will continue to add new resources with each request.

#### Use Status Code 201 ('Created') To Indicate a Successful Resource Creation

TODO

#### Include the URI of the Created Document Resource In The Location Header

TODO

#### Include the Identifier Of the Document Resource In the Response When Inserting Into a Collection Resource

TODO

#### Optionally Include a Representation of the Created Resource In The Response

If the representation is small enough, and particularly if it's values may differ from the entity included in the request, you can include a representation of the created resource in the response body. 

This saves the client having to do a further GET request on the document resource URI included in the response's Location header.

TODO

#### Use Status Code 415 ('Unsupported Media Type') is the Request Entity Is In An Unsupported Format

If your API supports JSON only for example, and the client sends a request body in XML (specifying the XML Mime Type as the request Content-Type header), use a 415 status code in the response to signify to the client that the format is unsupported.

#### Use Status Code 400 ('Bad Request') if the Request Entity Is Malformed

If the client has not formed the entity correctly in the request, then use a 400 status code response. This informs the client that they shouldn't repeat the request without modifications.

For example, the client may have missed a required property, or the data type for a property may be invalid.

```
POST /documents
{
    ... missing required 'name' property
}
```

#### Use Status Code 422 ('Unprocessable Entity') if the Request Entity Is Semantically Inaccurate

In cases where the request entity is well shaped and contains valid property types, but the entity is still unprocessable, use a 422 status response code.

For example, if a user changes their password to a blacklisted word:

```
PUT /users/{userId}
{
    "password": "blacklisted"
}
```