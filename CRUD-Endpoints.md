| Resource                  | GET                      | POST                      | PUT                         | DELETE
|---------------------------|--------------------------|---------------------------|-----------------------------|-------
| /users                    | Retrieves the collection | Create an additional item | Updates collection or Error | Error
| /users/123 (existing)     | Retrieves the item       | Updates item or Error     | Updates item                | Deletes the item
| /users/123 (non-existing) | Error                    | Error                     | Creates the item            | Error

Note that performing a DELETE on a collection returns an error response. The reason is because DELETE should be idempotent. If the collection is deleted, then repeated requests could end up deleting different collections that have been repopulated.

In the case of POSTing against an existing document resource or PUTing against a collection resource, the recommendation is to return an error response, rather than allowing the operation.