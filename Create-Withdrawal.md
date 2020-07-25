this

**Method**: POST

**Path**: /api/1/private/account/{accountId}/balance/{currency}/requestCryptoWithdrawal

**Authentication required**: required[Yes](https://github.com/qutla/rest_api_docs/wiki#authentication)

**Authentication required**: required[Optional](https://github.com/qutla/rest_api_docs/wiki#open-endpoints-where-authentication-is-optional)

**GET (URL) Parameters:**
* `accountId` _Required_
* `currency` _Required_



**POST (JSON Body) Parameters:**

* `address` _Required_

* `amount` _Required_

* `twoFactorToken`

### Successful Response

**HTTP Code**: `200 OK`

**Response body:**

```
{
    "user": {
        "id": ...,
        "displayName": ...,
        "bio": ... | null,
        "createdAt": ...,
        "accountsCount": ...,
        "avatar_url": ... | null,
        "banner_url": ... | null,
    }
}
```

### Error Response

Refer to the [error response](/qutla/rest_api_docs/wiki#error-responses) section.