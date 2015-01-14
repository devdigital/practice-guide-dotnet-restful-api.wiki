#### Use PUT to Update a Resource

The PUT request should contain the representation of the mutable properties of the entity that is being updated.

```
PUT /documents/{documentId}
{
   "name": "...",
   "type": "...",
   ...
}
```

#### Use Status Code 204 ('No Content') for a Successful Update

TODO

#### Use Status Code 415 ('Unsupported Media Type') is the Request Entity Is In An Unsupported Format

If your API supports JSON only for example, and the client sends a request body in XML (specifying the XML Mime Type as the request Content-Type header), use a 415 status code in the response to signify to the client that the format is unsupported.

#### Use Status Code 400 ('Bad Request') if the Request Entity Is Malformed

If the client has not formed the entity correctly in the request, then use a 400 status code response. This informs the client that they shouldn't repeat the request without modifications.

For example, the client may have missed a required property, or the data type for a property may be invalid.

#### Use Status Code 422 ('Unprocessable Entity') if the Request Entity Is Semantically Inaccurate

In cases where the request entity is well shaped and contains valid property types, but the entity is still unprocessable, use a 422 status response code.

For example, if a user attempts to update their password to a blacklisted word:

```
PUT /users/{userId}
{
    "password": "blacklisted"
}
```