# REST API `/api/v1/comment/`
:warning: **Authorization Header**: All requests must contain a Authorization Header.

`Authorization` `Bearer {JWT-Token}`

## Create new Comment
### Request

Endpoint: `POST` `/api/v1/comment`
```json
{
  "content": "String",
  "post_id": "UUID"
}
```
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

## Get Comments of Post
### Request

Endpoint: `GET` `/api/v1/comment/` `{post_id}/{page}`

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