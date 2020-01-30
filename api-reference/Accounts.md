# Transaction 

## `/api/v1/accounts?search=`

Search for accounts

### `GET`

#### Request Parameter

* `search?`: `<<search string>>`

#### Response body

```json
[
    {
        <<Account>>,
        "id_search": "account.id with highlighting",
        "name_search": "account.name with highlighting",
        "mail_search": "account.mail with highlighting",
        "username_search": "account.username with highlighting",
        "account_number_search": "account.account_number with highlighting",
        "permission_search": "account.permission with highlighting"
    }
]
```

## `/api/v1/account/{account_id}`

Get account by id

### `GET`

#### Request Parameter

* `account_id`: `00000000-0000-0000-0000-000000000000`

#### Response body

```json
<<Account>>
```