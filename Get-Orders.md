this

**Method**: GET

**Path**: /api/1/account/{accountId}/orders





**GET (URL) Parameters:**
* `accountId` _Required_

**Query (URL) Parameters:**

* `startOrderId`

* `offset`

* `limit`

* `market`

* `side`

* `type`

* `status`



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