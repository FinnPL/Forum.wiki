# REST API `/api/v1/comment/`
:warning: **Authorization Header**: All requests must contain a Authorization Header.

`Authorization` `Bearer {JWT-Token}`

## Create new Comment
### Request

Endpoint: `POST` `/api/v1/comment/add/`
```json
{
  "content": "String",
  "post_id": "UUID"
}
```

## Get Comments of Post
### Request

Endpoint: `GET` `/api/v1/comment/get/` `{post_id}/{page}`

### Response
```json
{
  "id": "UUID",
  "content": "String",
  "user_id": "UUID",
  "user_name": "String",
  "date": "Datetime",
}
```