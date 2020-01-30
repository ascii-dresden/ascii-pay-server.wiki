# Identification

`POST` `/api/v1/identify`

## Request Body

Identify bar-/qr-code
```
{
    "type": "barcode",
    "code": "<<barcode>>"
}
```

Identify nfc-card
```
{
    "type": "nfc",
    "id": "<<card-id>>"
}
```

Identify nfc-card with challenge-response
```
{
    "type": "nfc-secret",
    "id": "<<card-id>>",
    "challenge": "<<challenge from server>>",
    "response": "<<calculated response>>"
}
```

## Response body

Identifies as account
```
{
    "type": "account",
    "account": <<Account>>
}
```

Identifies as product
```
{
    "type": "product",
    "account": <<Product>>
}
```

nfc card needs challenge-response authentication
```
{
    "type": "authentication-needed",
    "id": "<<card-id>>",
    "key": "<<encryption key for nfc card>>",
    "challenge": "<<challenge from server>>"
}
```

nfc card is in registration process, write card secrets
```
{
    "type": "write-key",
    "id": "<<card-id>>",
    "key": "<<encryption key for nfc card>>",
    "secret": "<<nfc card secret to be stored on the card>>"
}
```