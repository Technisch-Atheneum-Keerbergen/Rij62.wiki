# User stories

## Admin

As an admin I want to view previous orders and products.

As an admin I want to click on an order to mark it as ready/in progress/picked up

## User

As a user I want to cancel an order that is not in progress.

As a user I want to create an order after I have payed.

As a user I want to make another order when I have already ordered and the order is not ready yet

As a user I want to see my orders and their status

As a user I want to see the status of my order

# API

> ![NOTE] Screen API
> When the screen api is made. There should probably be an endpoint added to get all the orders based on a filter
>

## Order status

- `Pending` The order has just been placed
- `InProgress` Work on the order has started
- `Ready` Work on the order has finished. The order is ready to be picked up
- `PickedUp` The order has been picked up by the user

## Create an order

```http
POST {{BASE_URL}}/api/order HTTP/1.1
Content-Type: application/json

{
  "items": [
    {
      "choices": [],
      "productId": 7
    },
    {
      "choices": [ // For this order the user chose product id 6 and 7 in a product step.
        6,
        7
      ],
      "productId": 5
    }
  ],
  "pickupTime": 0, // unix timestamp seconds
  "tableNumber": 0
}
```

```
<order id>
```

## Get order

Get an order (requires admin normal users should only be able to query the status of the order)

```http
GET {{BASE_URL}}/api/order/{{id}} HTTP/1.1
Authorization: Bearer {{debuglogin.response.body.$.token}}
```

```json
{
  "id": 4,
  "tableNumber": 0, // unix timestamp seconds
  "createdTime": 1774381773, // unix timestamp seconds
  "pickupTime": 0,
  "status": "Ready",
  "items": [
    {
      "id": 5, // id of the order item (not the same as the product id)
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
      "choices": []
    },
    {
      "id": 6,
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
      "choices": [6, 7] // The user chose product id 6 and 7 in the product steps
    }
  ]
}
```

## Get statuses of all the order items of an order

> ![NOTE] 
> This is accessible by everyone so the clients can poll their order status.

```http
GET {{BASE_URL}}/api/order/{{id}}/status HTTP/1.1
```

```json
[
  {
    "orderItemId": 1,
    "status": "Ready"
  }
]
```

## Update status of an orderItem

```http
PUT {{BASE_URL}}/api/order/{{id}}/status/{{orderItemId}} HTTP/1.1
Authorization: Bearer {{debuglogin.response.body.$.token}}
Content-Type: application/json

"Ready"
```
