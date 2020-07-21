Get user details.

**Method**: `GET`

**URL**: `/api/1/user/{userId}`

**Authentication required**: No

**GET (URL) Parameters:**

* **Required:** 
    * `userId` _integer_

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

Refer to the [error response](https://github.com/qutla/rest_api_docs/wiki#error-responses) section.