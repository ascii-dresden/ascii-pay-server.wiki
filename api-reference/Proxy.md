Additional routes availible if connected to the `authetication-proxy`

# `/request-payment-token`

Request a payment token from the current bar-/qr-code or nfc card.

## `POST`

### Request body

```json
{
    "amount": 420
}
```

### Response body

```json
```

# `/reauthenticate`

Reauthenticate the current nfc card. This should be used to trigger a key write for a new registerd nfc card.

## `GET`

### Request parameter

```json
```

### Response body

```json
```

# `/events`

## `event-stream`

### Connected

```
data: connected
```

### Ping

```
data: ping
```

### Message

```
data: <<Message>>
```

An account was registered at the proxy
```json
{
    "type": "account",
    "content": <<Account>>
}
```

A product was registered at the proxy
```json
{
    "type": "product",
    "content": <<Product>>
}
```

A new bar-/qr-code was registered at the proxy
```json
{
    "type": "qr-code",
    "content": {
        "code": "0000000"
    }
}
```

A new nfc card was registered at the proxy
```json
{
    "type": "nfc-card",
    "content": {
        "id": "00-00-00-00:00-00-00-00-00-00",
        "writeable": true
    }
}
```

A nfc card was removed from the proxy
```json
{
    "type": "remove-nfc-card"
}
```

A requested payment token was received at the proxy
```json
{
    "type": "payment-token",
    "content": {
        "token": "<<auth token>>"
    }
}
```

The payment request has timed out
```json
{
    "type": "payment-timeout"
}
```
