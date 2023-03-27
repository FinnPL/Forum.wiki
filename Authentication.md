# REST API `/api/v1/auth`

## Register
### Request

Endpoint: `POST` `/api/v1/auth/register`
```json
{
  "user_name": "String",
  "password": "String"
}
```

### Response
```json
{
  "token": "JWT-Token",
  "user_id": "UUID"
}
```

## LogIn
### Request

Endpoint: `POST` `/api/v1/auth/register`
```json
{
  "user_name": "String",
  "password": "String"
}
```

### Response
```json
{
  "token": "JWT-Token",
  "user_id": "UUID"
}
```
