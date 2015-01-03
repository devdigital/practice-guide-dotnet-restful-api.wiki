### REST

TODO

[Web API](http://www.asp.net/web-api) is Microsoft's recommended framework for developing RESTful services.

#### Verb Usage

| Resource                  | GET                      | POST                      | PUT                         | DELETE
|---------------------------|--------------------------|---------------------------|-----------------------------|-------
| /users                    | Retrieves the collection | Create an additional item | Updates collection or Error | Error
| /users/123 (existing)     | Retrieves the item       | Updates item or Error     | Updates item                | Deletes the item
| /users/123 (non-existing) | Error                    | Error                     | Creates the item            | Error

Note that performing a DELETE on a collection returns an error response. The reason is because DELETE should be idempotent. If the collection is deleted, then repeated requests could end up deleting different collections that have been repopulated.