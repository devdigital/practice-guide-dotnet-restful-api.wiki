## Use POST to Insert a 

## Use Status Code 201 ('Created') To Indicate a Successful Resource Creation

TODO

## Include the URI of the Created Document Resource In The Location Header

TODO

## Include the Identifier Of the Document Resource In the Response When Inserting Into a Collection Resource

TODO

## Optionally Include a Representation of the Created Resource In The Response

If the representation is small enough, and particularly if it's values may differ from the entity included in the request, you can include a representation of the created resource in the response body. 

This saves the client having to do a further GET request on the document resource URI included in the response's Location header.

TODO