this

**Method**: GET

**Path**: /api/1/account/{accountId}/balance/{currency}





**GET (URL) Parameters:**
* `accountId` _Required_
* `currency` _Required_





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