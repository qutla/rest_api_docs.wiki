this

**Method**: GET

**Path**: /api/1/withdrawal/{withdrawalId}





**GET (URL) Parameters:**
* `withdrawalId` _Required_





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