#### DELETE Must Be Used To Remove a Document Resource

You should use DELETE to remove a document resource from a collection or store resource.

```
DELETE /users/{userId}
```

#### Deletes On Existing Document Resources Should Return Status Code 204 ('No Content')

TODO

#### Deletes On Non-Existing Document Resources Must Return Status Code 404 ('Not Found')

Idempotency does not include status codes.

TODO

#### Deletes Should Result in the Document Resource Being Unavailable

DELETE has a specific meaning, and should only be used to remove resources from collections or stores. 

In other words if a client performs a DELETE request on a document resource, it must receive a 404 ('Not Found') response on any subsequent GET to the same URI. The server shouldn't do any form of 'soft' delete when the DELETE verb is used.

#### Use PUT Updates or POSTs on a Controller Resource To Perform a 'Soft' Delete

If you do wish to perform a 'soft' delete, then this shouldn't be modelled as a DELETE operation.

One option is to use a controller resource, where POST verbs must be used:

```
POST /users/{userId}/deactivate
```

Alternatively, you could use a PUT request on a document resource to perform an update:

```
PUT /users/{userId}
{
   ...
   active: false
}
```