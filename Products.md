# Products

## Description
This section describes the **product system** used in the bar ordering application.  
Products can be ordered by **external clients**, **local clients**, and managed by **admins**.

---

# User Stories

## External Client (Not in the bar)

As an external client I want to order a coffee and have it be **ready in 30 minutes** so that I can pick it up when I get there.

As an external client I want to order two cappuccinos, one of them with **lactose free milk** and the other with **normal milk**, and have them ready **as soon as possible**.

---

## Local Client (At a table)

As a local client I want to order a coffee, **instantly pay with Payconiq**, and have it **arrive at my table without having to know which table I am on.**

As a local client I want to order **a smoked salmon toast**, **pay with cash later**, and have it arrive at my table without having to know which table I am on.

As a local client I want to **see which allergens a product contains** because I don't want to die.

---

## Admin (Owner of the bar)

As an admin I want to **see which products are currently visible**.

As an admin I want to **change the availability of a product** to update the visibility for clients.

As an admin I want to **remove products that will not be available anymore**.

As an admin I want to **add products**.

As an admin I want to **edit a product**.

As an admin I want to **modify the VAT (BTW) of products**.

As an admin I want to **specify which allergens a product contains** because I don't want my customers to die.

As an admin I want to **see all products, including unavailable ones**.

As an admin I want to **show a different menu on weekdays**.

---

# API

## Get All Products

### Endpoint

```
GET /products
```

### Description
Returns a list of all available products.

---

### Response Example

```json
[
  {
    "Id": 0,
    "Title": {
      "EN": "Thing",
      "NL": "Ding"
    },
    "Price": 802473,
    "Stock": 5,
    "IsAvailable": true,
    "ImgURL": "https://rij62.be/assets/products/thing.png",
    "CategoryId": 2
  },
  {
    "Id": 2,
    "Title": {
      "EN": "The best food",
      "NL": "Het beste eten"
    },
    "Price": 1,
    "Stock": 1,
    "IsAvailable": true,
    "ImgURL": "https://rij62.be/assets/products/bestfood.png",
    "CategoryId": 0
  }
]
```

---

# Product Model

| Field | Type | Description |
|------|------|-------------|
| Id | int | Unique product identifier |
| Title | object | Product name in multiple languages |
| Price | int | Price of the product |
| Stock | int | Current available stock |
| IsAvailable | boolean | Whether the product is visible to clients |
| ImgURL | string | Image URL of the product |
| CategoryId | int | Category the product belongs to |

---

# Title Object

The `Title` field contains translations for the product name.

Example:

```json
{
  "EN": "Coffee",
  "NL": "Koffie"
}
```

| Field | Description |
|------|-------------|
| EN | English product name |
| NL | Dutch product name |
