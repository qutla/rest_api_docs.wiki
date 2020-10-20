Returns all events that changed a balance

**Method**: GET

**Path**: /api/1/account/{accountId}/balance/{currency}/history





**GET (URL) Parameters:**
* `accountId` _Required_
* `currency` _Required_

**Query (URL) Parameters:**

* `offset`

* `limit`



### Successful Response

**HTTP Code**: `200 OK`

**Response body:**

Response body will be a JSON string or empty

### Error Response

Refer to the [error response](/qutla/rest_api_docs/wiki#error-responses) section.