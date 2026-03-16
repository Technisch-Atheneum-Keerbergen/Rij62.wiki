

# API

### `GET /category`
Get all the product categories
### response
```
OK [
   {
      "id": 0,
      "name": { "English": "Cars", "Dutch": "Auto's" },
      "screenId": null,      
   },
   {
      "id": 1,
      "name": { "English": "Spicy", "Dutch": "Pikant" },
      "screenId": null,      
   },
   
]
```

## `GET /category/{id}`
### response
```
OK
{
      "id": 1,
      "name": { "English": "Spicy", "Dutch": "Pikant" },
      "screenId": null,      
}
```


## `PUT /category/{id}`
```
{
      "name": { "English": "Spicy", "Dutch": "Pikant" },
      "screenId": 3,      
}
```
Replace the product category with `id` with the one given in the body
### response
```
NOCONTENT
```

## `POST /cateogry`
```
{
      "name": { "English": "Spicy", "Dutch": "Pikant" },
      "screenId": 3,      
}
```
Creates a new product category and returns the Id of the created product category.
### response
```
OK 29
```

## `DELETE /product/{id}`
Delete the product category with id
### response
```
OK
```
