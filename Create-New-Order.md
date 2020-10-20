Create a new order

**Method**: POST

**Path**: /api/1/private/account/{accountId}/orders/add

**Authentication required**: [Yes](https://github.com/qutla/rest_api_docs/wiki#authentication)

**Authentication required**: [Optional](https://github.com/qutla/rest_api_docs/wiki#open-endpoints-where-authentication-is-optional)

**GET (URL) Parameters:**
* `accountId` _Required_



**POST (JSON Body) Parameters:**

* `market` _Required_

* `side` _Required_

* `type` _Required_

* `price`

* `quantity`

* `amount`

* `gloss`

### Successful Response

**HTTP Code**: `200 OK`

**Response body:**

Response body will be a JSON string or empty

### Error Response

Refer to the [error response](/qutla/rest_api_docs/wiki#error-responses) section.