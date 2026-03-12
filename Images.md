
# API

## `GET /api/image/{id}.png`
Gets an image by name
### Response
```
OK <image data>
```

## `DELETE /api/image/{id}.png`
Deletes the image
### Response
```
OK
```

## `POST /api/image`
```
<image data>
```
Upload an image
### Response
```
OK <image_id>
```