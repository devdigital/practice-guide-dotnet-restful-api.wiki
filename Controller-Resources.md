## POST Must Be Used to Execute Controller Resources

POST is intended to not be idempotent, so it is the most suitable HTTP verb to use to execute a controller resource.

You can use the headers or body of the POST request to send inputs to the controller resource.

```
POST /emails/{emailId}/send
```

## Status Code 202 ('Accepted') Must Be Used to Indicate the Start of an Asynchronous Controller Resource

TODO