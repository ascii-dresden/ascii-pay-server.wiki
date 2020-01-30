# Defenitions 

- Attributes that end with a question mark `?` (eg. `mail?`) are nullable.
- All money related values are in cents.

## `Permission`

```json
["DEFAULT", "MEMBER", "ADMIN"]
```

## `Account`

```json
{
    "id": "00000000-0000-0000-0000-000000000000",
    "credit": 420,
    "minimum_credit": -1000,
    "name": "full name",
    "mail": "john.doe@example.com",
    "username": "john",
    "account_number": "0000 0000 0000 0000",
    "permission": <<Permission>>
}
```

## `Price`

```json
{
    "validity_start": 1970-01-01,
    "value": 420
}
```

## `Category`

```json
{
    "id": "00000000-0000-0000-0000-000000000000",
    "name": "category name",
    "prices": [
        <<Price>>
    ],
    "current_price?": 420
}
```

## `Product`

```json
{
    "id": "00000000-0000-0000-0000-000000000000",
    "name": "prodcut name",
    "category?": <<Category>>,
    "image?": "/url/to/image.jpg",
    "prices": [
        <<Price>>
    ],
    "current_price?": 420,
    "barcode?": "0000000"
}
```

## `Transaction`

```json
{
    "id": "00000000-0000-0000-0000-000000000000",
    "account_id": "00000000-0000-0000-0000-000000000000",
    "cashier_id?": "00000000-0000-0000-0000-000000000000",
    "total": 420,
    "date": "2020-31-01T13:37:00"
}
```
