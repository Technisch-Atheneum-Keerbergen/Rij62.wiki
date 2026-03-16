# User stories
As an admin I want to view previous orders and products.
As a user I want to cancel an order that is not in progress.


# API

## `POST /order`
Create a new order and returns the order id
```
{
   "tableNumber": 2,
}
```
## Response
```
OK 3
```

## `GET /order?limit`
Get <limit> orders sorted by pickup time.
## Response
```
OK {
 "tableNumber": 2,
 "status": 0,
}
```
