# API

API for categories and root categories

## Get all categories

```http
GET {{BASE_URL}}/api/category HTTP/1.1
```

```json
[
  {
    "id": 1,
    "name": {
      "English": "Snacks",
      "Dutch": "Snacks"
    },
    "rootCategory": "Food"
  },
  {
    "id": 2,
    "name": {
      "English": "Croques",
      "Dutch": "Croques"
    },
    "rootCategory": "Food"
  },
  {
    "id": 3,
    "name": {
      "English": "Koude snacks",
      "Dutch": "Cold snacks"
    },
    "rootCategory": "Food"
  },
  {
    "id": 4,
    "name": {
      "English": "Warme snacks",
      "Dutch": "Warm snacks"
    },
    "rootCategory": "Food"
  },
  {
    "id": 5,
    "name": {
      "English": "Gerechten",
      "Dutch": "Dishes"
    },
    "rootCategory": "Food"
  },
  {
    "id": 6,
    "name": {
      "English": "Suggesties",
      "Dutch": "Suggestions"
    },
    "rootCategory": "Food"
  }
]
```

## Get category

```http
GET {{BASE_URL}}/api/category/{{id}} HTTP/1.1
```

```json
{
  "id": 2,
  "name": {
    "English": "Croques",
    "Dutch": "Croques"
  },
  "rootCategory": "Food"
}
```

## Update category

```http
PUT {{BASE_URL}}/api/category/{{id}} HTTP/1.1
Authorization: Bearer {{debuglogin.response.body.$.token}}
Content-Type: application/json

{
  "name": {
    "Dutch": "Dingen",
    "English": "Things"
  },
  "rootCategory": "Food"
}
```

## Create category

Creates a new product category and returns the Id of the created product category.

```http

POST {{BASE_URL}}/api/category HTTP/1.1
Authorization: Bearer {{debuglogin.response.body.$.token}}
Content-Type: application/json

{
  "name": {
    "Dutch": "Dingen",
    "English": "Things"
  },
  "rootCategory": "Food"
}
```

```
<category id>
```

## Delete category

Deletes the category with id `id` and moves all of its products to the category with id `destId`

```http
DELETE {{BASE_URL}}/api/category/{{id}}?moveProducts={{destId}} HTTP/1.1
Authorization: Bearer {{debuglogin.response.body.$.token}}
```

## Get all root categories

```http
GET {{BASE_URL}}/api/category/root HTTP/1.1
```

```json
["Food", "Drinks", "Shop"]
```
