# `/api/v1/auth`

## `GET`

Get the current logged in account or 401

### Response body

```json
<<Account>>
```

## `POST`

Login

### Request Body

```json
{
    "username": "john doe",
    "password": "password"
}
```

## `DELETE`

Logout
