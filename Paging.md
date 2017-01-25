#### Use the Query String to Paginate Collection or Store Resources

TODO

```
GET /documents?page=1&pageSize=25
```

#### Include Paging Details and Items in the Response

```
{
  "paging": {
      "currentPage": 1,
      "pageSize": 25,
      "itemsOnPage": 10,
      "totalPages": 1,
      "totalItems": 10
  },
  "items": [
    {
      "id": "<guid>",
      "username": "example@example.com",
      "forename": "..."
    }
  ]
}
```

#### Return a standard response when no items are found

```
{
  "paging": {
      "currentPage": 0,
      "pageSize": 25,
      "itemsOnPage": 0,
      "totalPages": 0,
      "totalItems": 0
  },
  "items": []
}
```

Clients should use the `totalItems` paging property to determine when to show a 'no items' message.

#### Within Swagger

```
responses:
  200:
    description: A collection of items
    schema:
      $ref: '#/definitions/PagedItems'

...

definitions:
  Item:
    type: object
    properties:
      id:
        type: string
        format: guid
  PagedItems:
    type: object
    properties:
      paging:
        $ref: '#/definitions/Paging'
      items:
        type: array
        items:
          $ref: '#/definitions/Item'
  Paging:
    type: object
    properties:
      currentPage:
        type: number
        description: The current page
      pageSize:
        type: number
        description: The page size
      itemsOnPage:
        type: number
        description: Items on the current page
      totalPages:
        type: number
        description: Total number of pages available
      totalItems:
        type: number
        description: Total number of items available
```