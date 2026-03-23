# User stories

## Admin

As an admin I want to view previous orders and products.

As an admin I want to click on an order to mark it as ready/in progress/picked up

## User

As a user I want to cancel an order that is not in progress.

As a user I want to create an order after I have payed.

As a user I want to see the status of my order

# API

## Order status

- `Pending` The order has just been placed
- `InProgress` Work on the order has started
- `Ready` Work on the order has finished. The order is ready to be picked up
- `PickedUp` The order has been picked up by the user

## `POST /order`

Create a new order and returns the order id

```json
{
  "tableNumber": 2,
  "pickupTime": 3048038075, // unix timestamp seconds
  "items": [
    { "ProductId": 0, "steps": [] },
    { "ProductId": 2, "steps": [] },
    {
      "ProductId": 3,
      "steps": [
        { "choices": [0, 2, 4] } // In step 1 the user has chosen product with id 0, 2 and 4
      ]
    }
  ]
}
```

## Response

```
OK 3
```

## `GET /order/<id>`

Get an order (requires admin normal users should only be able to query the status of the order)

## Response

```json
OK {
 "id": 9,
 "createdTime": 3800498304, // unix timestamp seconds
 "pickupTime": 38043087403, // unix timestamp seconds
 "tableNumber": 2,
 "status": "InProgress"
 "items": [
   {
      "id": 930, // IMPORTANT: not the same as product id
      "price": 3,
      "btw": 2,
      "title": { "English": "Chicken", "Dutch": "Kip"},
      "description": { "English": "The best chicken", "Dutch": "De beste kip" },
   },
   {
      "id": 930, // IMPORTANT: not the same as product id
      "price": 100,
      "btw": 3,
      "title": { "English": "Cappuccino", "Dutch": "Cappuccino"},
      "description": { "English": "A type of coffee", "Dutch": "Een soort coffie" },
   }
  ]
}
```

## `GET /order/<id>/status`

Get the status of an order

## Response

```json
OK "Ready"
```

## `PUT /order/<id>/status`

Set the status of an order

```json
"Ready"
```

## Response

```
OK
```
