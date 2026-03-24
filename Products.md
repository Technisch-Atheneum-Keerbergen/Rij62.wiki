# Products

# User stories

## External client: (Not in the bar)

As an external client I want to order a coffee and have it be **ready in 30 minutes** so that I can pick it up when I get there.

As an external client I want to order two cappuccinos, one of them with lactose free milk and the other with normal milk and have them ready **as soon as possible**.

## Local client: (At a table)

As a local client I want to order a coffee, **instantly pay with Payconic**, and have it **arrive at my table without having to know which table I am on.**

As a local client I want to order A smoked salmon toast, **pay with cash later** and have it arrive at my table without having to know which table I am on.

As a local client I want see which allergens a product contains because I don't want to die.

## Admin: (The owner of the bar)

As an admin I want to see which products are currently visible.

As an admin I want to change the availability of a product to update the visibility for clients.

As an admin I want to remove products that wont be available anymore.

As an admin I want to add products.

As an admin I want to edit a product.

As an admin I want to edit the title and description of a product in both English and Dutch.

As an admin I want to modify the BTW of products

As an admin I want to specify which allergens a product contains because I don't want my customers to die.

As an admin I want to see all products, including unavailable ones.

As an admin I want to be able to show a different menu on weekdays.

# API

## Get all Products

```http
GET {{BASE_URL}}/api/product
```

```json
{
  "id": 7,
  "title": {
    "English": "Food",
    "Dutch": "Eten"
  },
  "description": {
    "English": "The best food",
    "Dutch": "Het beste eten"
  },
  "price": 1,
  "btw": 20,
  "stock": 1,
  "isAvailable": true,
  "imgURL": "https://rij62.be/assets/products/bestfood.png",
  "categoryId": 1,
  "steps": []
}
```

## Get product

Get a product by id

```http
GET {{BASE_URL}}/api/product/{{id}}
```

```json
{
  "id": 5,
  "title": {
    "English": "Food",
    "Dutch": "Eten"
  },
  "description": {
    "English": "Not the best food",
    "Dutch": "Niet het beste eten"
  },
  "price": 10,
  "btw": 10,
  "stock": 3,
  "isAvailable": false,
  "imgURL": "strawberies",
  "categoryId": 0,
  "steps": [
    {
      "id": 6,
      "title": {
        "English": "Choose a type of milk",
        "Dutch": "Kies een soort melk"
      },
      "multipleChoice": false,
      "defaultOptionId": null,
      "options": [
        {
          "id": 7,
          "title": {
            "English": "Lactose free milk",
            "Dutch": "Lactose vrije melk"
          },
          "description": {
            "English": "You know",
            "Dutch": "Je weet wel"
          },
          "price": 1,
          "btw": 20,
          "stock": 1,
          "isAvailable": true,
          "imgURL": "MILK.png",
          "categoryId": 1,
          "steps": []
        },
        {
          "id": 6,
          "title": {
            "English": "Normal milk",
            "Dutch": "Normale melk"
          },
          "description": {
            "English": "milk",
            "Dutch": "melk"
          },
          "price": 10,
          "btw": 10,
          "stock": 3,
          "isAvailable": false,
          "imgURL": "MILK.png",
          "categoryId": 0,
          "steps": []
        }
      ]
    }
  ]
}
```

## `PUT /product/{id}`

```json
{
  "title": { "English": "The best food", "Dutch": "Het beste eten" },
  "price": 1,
  "btw": 19,
  "stock": 1,
  "isAvailible": true,
  "imgURL": "https://rij62.be/assets/products/bestfood.png",
  "categoryId": 0
}
```

Replace the product with `id` with the one given in the body

### response

```
NOCONTENT
```

## Create a product
```http
POST {{BASE_URL}}/api/product HTTP/1.1
Authorization: Bearer {{TOKEN}}

{
  "btw": 20,
  "categoryId": 0,
  "description": {
    "Dutch": "Het beste eten",
    "English": "The best food"
  },
  "imgURL": "https://rij62.be/assets/products/bestfood.png",
  "isAvailable": true,
  "price": 1,
  "stock": 1,
  "title": {
    "Dutch": "Eten",
    "English": "Food"
  }
}

```
```http
OK

<id of created product>
```

## `POST /product/{id}/step`

```json
{
  "title": { "English": "Choose milk", "Dutch": "Kies melk" },
  "defaultOptionId": 0, // Default selected option is product id 0 (see options array)
  "multipleChoice": false, // Allow the user to choose multiple milk
  "options": [0, 1] // Product id's
}
```

Creates a new product step on the product with {id}. Returns the id of the created step

### response

```
OK 1
```

## `DELETE /product/{id}/step/{stepId}`

Deletes a step

### response

```
OK
```

## `DELETE /product/{id}`

Delete the product with id

### response

```
OK
```
