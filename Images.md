
# API

## `GET /api/image/{id}`
Gets an image by name
### Response
```
OK <image data>
```

## `DELETE /api/image/{id}`
Deletes the image
### Response
```
OK
```

## `POST /api/image`
```
form
image=<image_file>
```
Upload an image
### Response
```
OK <image_id>
```