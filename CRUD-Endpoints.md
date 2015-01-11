## Recommended Responses

| Resource                  | Example         | GET                      | POST                      | PUT                         | DELETE
|---------------------------|-----------------|--------------------------|---------------------------|-----------------------------|-----------------
| Document (existing)       | /users/123      | Retrieves the item       | Error                     | Updates item                | Deletes the item
| Document (non-existing)   | /users/123      | Error                    | Error                     | Error                       | Error
| Collection (existing)     | /users          | Retrieves the collection | Create an additional item | Error                       | Error*
| Collection (non-existing) | /users          | Error                    | Error                     | Error                       | Error
| Store (root)              | /bookmarks      | Retrieves the collection | Error                     | Error                       | Error
| Store (item existing)     | /bookmarks/test | Retrieves the item       | Error                     | Updates item                | Deletes the item
| Store (item non-existing) | /bookmarks/test | Error                    | Error                     | Creates the item            | Error
| Controller                | /email/send     | Error                    | Executes the command      | Error                       | Error

* Note that performing a DELETE on a collection returns an error response. The reason is because DELETE should be idempotent. If the collection is deleted, then repeated requests could end up deleting different collections that have been repopulated.