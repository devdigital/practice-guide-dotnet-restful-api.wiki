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

* `missing` - the resource (e.g. User) does not exist
* `missing-field` - the required field (e.g. forename) has not been specified
* `invalid` - the field (e.g. forename) format is invalid
* `already-exists` - the resource (e.g. User) already exists