#### Design a standard error response

Example

```
{
  "message": "...",
  "errors": [
    {
      "resource": "user",
      "field": "forename",
      "code": "missing-field"
    }
  ]
}
```

Where `code` can be:

* `missing` - the resource (e.g. user) does not exist
* `missing-field` - the required field (e.g. forename) has not been specified
* `invalid` - the field (e.g. forename) format is invalid
* `already-exists` - the resource (e.g. user) already exists

#### Within Swagger

```
responses:
  500:
    description: Internal server error
    schema:
      $ref: '#/definitions/ErrorResponse'

...

definitions:
  ErrorResponse:
    type: object
    properties:
      message:
        type: string
      errors:
        type: array
        items:
          $ref: '#/definitions/Error'
  Error:
    type: object
    properties:
      resource: 
        type: string
      field:
        type: string
      code:
        type: string
        enum: ["missing", "missing-field", "invalid", "already-exists"]
```