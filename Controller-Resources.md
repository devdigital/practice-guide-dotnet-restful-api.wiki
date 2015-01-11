#### Use POST to Execute Controller Resources

POST is intended to not be idempotent, so it is the most suitable HTTP verb to use to execute a controller resource.

You can use the headers or body of the POST request to send inputs to the controller resource.

```
POST /emails/{emailId}/send
```

#### Use Status Code 202 ('Accepted') to Indicate the Start of an Asynchronous Controller Resource

TODO

#### Controller Resource vs PATCH

It may be unclear when to use a PATCH (partial update) operation to perform an update of a resource, an when to use a controller resource as an alternative.

For example, suppose your API allowed a document to be marked as 'read'. You could design this using a PATCH:

```
PATCH /documents/{documentId}
{
   ...
   "read": true
}
```

Alternatively, you could design this using a controller resource (which should be invoked with a POST method):

```
POST /documents/{documentId}/read
POST /documents/{documentId}/unread
```

The choice should come down to how much flexibility you wish to give to clients, vs how easy the API is for a client to consume. The controller resource is easier for a client to use, but doesn't offer them the ability to update many properties at once, which the PATCH approach allows.

The controller resource would be a good choice if the 'read' property was the only property of a document that a client can update, and if it is likely to be the only property going forward. 

If the number of properties of a document that are mutable is likely to grow in the future, then the PATCH approach may be a better choice, as the controller resource approach doesn't scale very well - i.e. having a separate URI for every property of a document that is mutable would make it difficult to evolve those properties as your API grows.