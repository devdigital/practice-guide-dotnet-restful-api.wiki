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

#### Use Status Code 415 ('Unsupported Media Type') if the Request Entity Is In An Unsupported Format

If your API supports JSON only for example, and the client sends a request body in XML (specifying the XML Mime Type as the request Content-Type header), use a 415 status code in the response to signify to the client that the format is unsupported.

#### Use Status Code 400 ('Bad Request') if the Request Entity Is Malformed

If the client has not formed the entity correctly in the request, then use a 400 status code response. This informs the client that they shouldn't repeat the request without modifications.

For example, the client may have specified an `age` field as a string, rather than the expected number, or they may have missed a required field completely from the request body. 

#### Use Status Code 422 ('Unprocessable Entity') if the Request Entity Is Semantically Inaccurate

In cases where the request entity is well shaped and contains valid property types, but the entity is still unprocessable, use a 422 status response code.

For example, if a string field is an invalid length, or a number field invalidates the minimum/maximum values, or if a user attempts to update their password to a blacklisted word:

```
PUT /users/{userId}
{
    "password": "blacklisted"
}
```

#### Use Status Code 409 ('Conflict') if a resource already exists or there is an edit conflict

If you are performing a PUT update, or a POST creation, and a unique constraint is violated, then use a 409 status response code.

You should also use this code if there is an edit conflict - for example any optimistic or pessimistic locking in concurrent systems.