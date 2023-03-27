# REST API `/api/v1/user/`
:warning: **Authorization Header**: All requests must contain a Authorization Header.

`Authorization` `Bearer {JWT-Token}`

## Get User
### Request

Endpoint: `GET` `/api/v1/user/` `{id}`
### Response
```json
{
  "id": "UUID",
  "user_name": "String",
  "bio": "String"
}
```

## Search User
### Request

Endpoint: `GET` `/api/v1/user/search/` `{query}/{page}`
### Response
```json
{
  {
    "id": "UUID",
    "user_name": "String",
    "bio": "String"
  },
  {
    "id": "UUID",
    "user_name": "String",
    "bio": "String"
  }
}
```
## Update Bio of User
### Request

Endpoint: `PUT` `/api/v1/user/update/` `{Bio}`
### Response
```json
{
  "id": "UUID",
  "user_name": "String",
  "bio": "String"
}
```