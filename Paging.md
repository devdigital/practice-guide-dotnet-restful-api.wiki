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
      "id": "8bf84292-2ba7-4605-a77c-054a55b64085",
      "username": "example@example.com",
      "forename": "..."
    }
  ]
}
```