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
```http
### Create a product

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

<created product id>
```


### `GET /product`

Get all the products

### response

```json
OK [
   {
      "id": 0,
      "title": { "English": "Thing", "Dutch": "Ding" },
      "price": 802473,
      "btw": 5,
      "stock": 5,
      "isAvailible": true,
      "imgURL": "https://rij62.be/assets/products/thing.png",
      "categoryId": 2,
      "steps": []

   },
   {
      "id": 2,
      "title": { "English": "The best food", "Dutch": "Het beste eten" },
      "price": 1,
      "stock": 1,
      "isAvailible": true,
      "imgURL": "https://rij62.be/assets/products/bestfood.png",
      "categoryId": 0,
      "steps":[]
   }
]
```

## `GET /product/{id}`

### response

```json
OK
{
      "id": 2,
      "title": { "English": "The best food", "Dutch": "Het beste eten" },
      "price": 1,
      "stock": 1,
      "isAvailible": true,
      "imgURL": "https://rij62.be/assets/products/bestfood.png",
      "categoryId": 0,
      "steps":[]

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

## `POST /product`

```json
{
  "title": { "English": "The best food", "Dutch": "Het beste eten" },
  "price": 1,
  "btw": 20,
  "stock": 1,
  "isAvailible": true,
  "imgURL": "https://rij62.be/assets/products/bestfood.png",
  "categoryId": 0
  // If you want to add steps see POST /product/{id}/step
}
```

Creates a new product and returns the Id of the created product.

### response

```
OK 29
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
