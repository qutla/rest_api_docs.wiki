Get the details of the currently Authenticated User along with basic
subscription information.

**URL**: `/api/1/`

**Method**: `GET` | `POST`

**Authentication required**: [Yes](https://github.com/qutla/rest_api_docs/wiki#authentication) | No | [Optional](https://github.com/qutla/rest_api_docs/wiki#open-endpoints-where-authentication-is-optional)

**Permissions required**: None | [API RULE](https://github.com/qutla/rest_api_docs/wiki#api_key_rules) - `WITHDRAWAL`

**GET (URL) Parameters:**

* **Required:** 
    * `id` _integer_ | _string_ | _float_as_string_
* **Optional:**
    * `name` _alphanumeric_

**POST Format:** JSON, UTF-8 encoded

**POST Parameters:**

* **Required:** 
    * `id` _integer_ | _string_ | _float_as_string_
* **Optional:**
    * `name` _alphanumeric_

### Successful Response

**HTTP Code**: `200 OK`

**Response body (exact | example):**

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