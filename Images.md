
# API

## `GET /api/images/{id}`
Gets an image by name
### Response
```
OK <image data>
```

## `DELETE /api/images/{id}`
Deletes the image
### Response
```
OK
```

## `POST /api/images`
```
<image data>
```
Upload an image
### Response
```
OK <image_id>
```