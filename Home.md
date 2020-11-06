This is the REST API documentation for Qutla. A new type of cryptocurrency exchange, it eliminates information asymmetry in markets by providing maximum market data to all participants. You can read more about it [here](https://medium.com/qutla), or go to [qutla.com](https://qutla.com).

#### Definitions

* **User Profile** / `userId`: This is a top-level object.
* **Account** / `accountId`: All financial properties and activities belong to an **account**. There is no default **account**, it always has to be explicitly identified if needed.
* **Market** / `marketName`: Is a market where two assets are exchanged, an example value for `marketName` would be "_btc_usdt_".
* **Base Currency** / `baseCurrency`: The asset being sold or bought in a **market**.
* **Quote Currency** / `quoteCurrency`: The asset used to set the price of the **base currency**.
* **Order** / `orderId`: A request to buy or sell an asset.
* **Gloss**: An optional comment that can be submitted with an **order**, it's intended to be publicly viewable.
* **Trade** / `tradeId`: The resulting exchange of an asset between two **orders** that are a match for each other, it will always be related to two **orders**. An **order** however, can have any number of trades (including zero).
* **Balance** / `currency`: The amount of currency that a specific **account** holds, an example value for `currency` would be "_btc_".
* **Deposit** / `depositId`: A deposit of an asset from outside the exchange into an **account**.
* **Withdrawal** / `withdrawalId`: A withdrawal of an asset from an **account** to a destination outside the exchange.
* **History**: All events that change a **balance**.

#### Relationship Diagram

<p align="center">
    <img alt="Relationships diagram" width="600" src="https://user-images.githubusercontent.com/67799611/87478511-904f4500-c632-11ea-8a09-e38baee65e34.png">
</p>

#### Endpoints

The base URL for all requests should be [`https://qutla.com`](https://qutla.com). There are three types of endpoints:

* [Open Endpoints](#open-endpoints)
* [Open Endpoints where Authentication is Optional](#open-endpoints-where-authentication-is-optional)
* [Private Endpoints where Authentication is Required](#private-endpoints-where-authentication-is-required)

## Open Endpoints

These are endpoints that provide public data.

**User Data**

* [Get User](Get-User) : `GET /api/1/user/{userId}`
* [List Accounts](List-Accounts) : `GET /api/1/user/{userId}/accounts`

**Market Data**

* [Get Inventory](Get-Inventory) : `GET /api/1/inventory`
* [Get Orderbook](Get-Orderbook) : `GET /api/1/market/{marketName}/orderbook`
* [Get Asks](Get-Asks) : `GET /api/1/market/{marketName}/orderbook/asks`
* [Get Bids](Get-Bids) : `GET /api/1/market/{marketName}/orderbook/bids`
* [Get Trades](Get-Market-Trades) : `GET /api/1/market/{marketName}/trades`
* [Get Glosses](Get-Glosses) : `GET /api/1/market/{marketName}/glosses`
* [Get Candlestick Data](Get-Candlestick-Data) : `GET /api/1/market/{marketName}/candlesticks/{interval}`
* [Get Depth Data](Get-Depth-Data) : `GET /api/1/market/{marketName}/pricelevels/{step}`

## Open Endpoints where Authentication is Optional

These are endpoints that provide public data.

However, if authentication is provided, they will return additional data that is specific to the authenticated account. When authentication is provided, access is only allowed to data that belongs to the authenticated account. The response will behave as follows:

<br/>

|  | **Authentication Included** | **Authentication Excluded** |
|-|:-:|:-:|
| **Requesting Self-account Data** | _Returns Public + Private Data_ | _Returns Public Data_ |
| **Requesting Other-account Data** | _Not Allowed_ | _Returns Public Data_ |

<br/>

* [Get Account](Get-Account) : `GET /api/1/account/{accountId}`
* [Get Order](Get-Order) : `GET /api/1/order/{orderId}`
* [Get Orders](Get-Orders) : `GET /api/1/account/{accountId}/orders`
* [Get Trade](Get-Trade) : `GET /api/1/order/{orderId}/trade/{tradeId}`
* [Get Trades](Get-Trades) : `GET /api/1/order/{orderId}/trades`
* [Get Balance](Get-Balance) : `GET /api/1/account/{accountId}/balance/{currency}`
* [Get Balances](Get-Balances) : `GET /api/1/account/{accountId}/balances`
* [Get Transfer](Get-Transfer) : `GET /api/1/account/{accountId}/transfer/{transferId}`
* [Get Transfers](Get-Transfers) : `GET /api/1/account/{accountId}/balance/{currency}/transfers`
* [Get Withdrawal](Get-Withdrawal) : `GET /api/1/withdrawal/{withdrawalId}`
* [Get Withdrawals](Get-Withdrawals) : `GET /api/1/account/{accountId}/balance/{currency}/withdrawals`
* [Get Deposit](Get-Deposit) : `GET /api/1/deposit/{depositId}`
* [Get Deposits](Get-Deposits) : `GET /api/1/account/{accountId}/balance/{currency}/deposits`
* [List History](List-History) : `GET /api/1/account/{accountId}/balance/{currency}/history`

## Private Endpoints where Authentication is Required

These endpoints always require authentication.

* [Create New Order](Create-New-Order) : `POST /api/1/private/account/{accountId}/orders/add`
* [Cancel Existing Order](Cancel-Existing-Order) : `POST /api/1/private/account/{accountId}/orders/{orderId}/cancel`
* [Create Withdrawal](Create-Withdrawal) : `POST /api/1/private/account/{accountId}/balance/{currency}/requestCryptoWithdrawal`
* [Transfer Between Accounts](Transfer-Between-Accounts) : `POST /api/1/private/account/{accountId}/balance/{currency}/requestTransfer`
`

## Authentication

Authentication credentials consist of an `apiKey` and an `apiSecret`. Credentials are limited to one **account**, and an **account** can only have one set of credentials.

**Generating Credentials**

1. Login to [qutla.com](https://qutla.com).
2. Click on your display name on the top-right corner, then click "MY ACCOUNTS".
3. Click on the "ACCOUNT ID" of the **account** which you want to create credentials for.
4. Under "API KEY" click "GENERATE", on the pop-up click "GENERATE" again.
5. Copy the `apiKey` and `apiSecret` and save them in a safe location.
<a name="api_key_rules"></a>
6. After clicking "OK", click "EDIT" under "API KEY RULES" and select the permissions that you want to allow the credentials to perform.

**WARNING** _Anyone with access to the credentials can preform authenticated requests on the account. In addition, granting a "WITHDRAWAL" permission will allow the credentials to make withdrawals without going through an email confirmation or 2-factor verification - regardless if they're enabled or not._

**Signing Requests**

To sign a request, the following parameters are needed:

* `method` Uppercase HTTP method.
* `path` Path starting from the first "/", not including "http://qutla.com".
* `api_key` The API key generated above.
* `timestamp` Unix Epoch timestamp in seconds.
* `payload` The raw body (JSON as a string), used only for "POST" requests. For "GET" requests, it will be an empty string "".

Concatenate them into a string in the same order they are listed above, then run them through a sha256 HMAC function and sign them using `apiSecret`. It would look like this:

`signature` = sha256_hmac(`method + path + api_key + timestamp + payload`, `apiSecret`)

The encoding of `signature` should be in base64.

Then make the request using the following headers:

* `api_key` The API key
* `api_signature` The generated signature above
* `api_timestamp` The same timestamp used to sign the request

**Example 1**

Given that:

* `method`: POST
* `path`: /api/1/private/account/8/balance/btc/requestCryptoWithdrawal
* `api_key`: 1MwXXOIfbhetaGFg2VIwCD74erq88wzefbG4QzgEgl5T_b2keJXA1-3wQSw2g28W
* `apiSecret`: ylgwBFRYGlsHsX_G
* `timestamp`: 1603774136
* `payload`: {"amount":"0.5","address":"1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa"}

sha256_hmac(`method + path + api_key + timestamp + payload`, `apiSecret`) = DDqPIDlNZvxNdhbSqGnRGKwvUPQ6e3nM9SilwUaVKtI=

Add the following headers to the request:

* `api_key`: 1MwXXOIfbhetaGFg2VIwCD74erq88wzefbG4QzgEgl5T_b2keJXA1-3wQSw2g28W
* `api_signature`: DDqPIDlNZvxNdhbSqGnRGKwvUPQ6e3nM9SilwUaVKtI=
* `api_timestamp`: 1603774136

**Example 2**

Given that:

* `method`: GET
* `path`: /api/1/account/8/balances?offset=0&limit=10
* `api_key`: 1MwXXOIfbhetaGFg2VIwCD74erq88wzefbG4QzgEgl5T_b2keJXA1-3wQSw2g28W
* `apiSecret`: ylgwBFRYGlsHsX_G
* `timestamp`: 1603776837
* `payload`: 

sha256_hmac(`method + path + api_key + timestamp + payload`, `apiSecret`) = Fjd4rB/cxvjR/eWbVb7JdNCKjEVFqF/F42xuScLg/cU=

Add the following headers to the request:

* `api_key`: 1MwXXOIfbhetaGFg2VIwCD74erq88wzefbG4QzgEgl5T_b2keJXA1-3wQSw2g28W
* `api_signature`: DDqPIDlNZvxNdhbSqGnRGKwvUPQ6e3nM9SilwUaVKtI=
* `api_timestamp`: 1603776837

## Error Responses

If the request results in an error, the HTTP response code will be something other than `200`. In addition, the response body will contain a JSON object with the error details. Example:

```json
{
    "statusCode": 400,
    "error": "Bad Request",
    "message": "INSUFFICIENT_BALANCE"
}
```