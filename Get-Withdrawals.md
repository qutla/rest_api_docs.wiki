this

**Method**: GET

**Path**: /api/1/account/{accountId}/balance/{currency}/withdrawals





**GET (URL) Parameters:**
* `accountId` _Required_
* `currency` _Required_

**Query (URL) Parameters:**

* `offset`

* `limit`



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