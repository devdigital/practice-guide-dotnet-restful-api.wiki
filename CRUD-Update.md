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

#### Use Status Code 