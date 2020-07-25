this

**Method**: GET

**Path**: /api/1/order/{orderId}/trade/{tradeId}





**GET (URL) Parameters:**
* `orderId` _Required_
* `tradeId` _Required_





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