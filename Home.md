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

The base URL for all requests should be [`https://qutla.com`](https://qutla.com). There are 3 types of endpoints:

* [Open Endpoints](#open-endpoints)
* [Open Endpoints where Authentication is Optional](#open-endpoints-where-authentication-is-optional)
* [Private Endpoints where Authentication is Required](#private-endpoints-where-authentication-is-required)

## Open Endpoints

These are endpoints that provide public data.

**User Data**

* [Get User](file.md) : `GET /api/1/user/{userId}`
* [Get User Accounts](file.md) : `GET /api/1/user/{userId}/accounts`

**Market Data**

* [Get Inventory](file.md) : `GET /api/1/inventory`
* [Get Orderbook](file.md) : `GET /api/1/market/{marketName}/orderbook`
* [Get Asks](file.md) : `GET /api/1/market/{marketName}/orderbook/asks`
* [Get Bids](file.md) : `GET /api/1/market/{marketName}/orderbook/bids`
* [Get Trades](file.md) : `GET /api/1/market/{marketName}/trades`
* [Get Glosses](file.md) : `GET /api/1/market/{marketName}/glosses`
* [Get Candlestick Data](file.md) : `GET /api/1/market/{marketName}/candlesticks/{interval}`
* [Get Depth Data](file.md) : `GET /api/1/market/{marketName}/pricelevels/{step}`

## Open Endpoints where Authentication is Optional

These are endpoints that provide public data.

However, if authentication is provided, they will return additional data that is specific to the authenticated account. When authentication is provided, access is only allowed to data that belongs to the authenticated account. The response will behave as follows:

<br/>

|  | **Authentication Included** | **Authentication Excluded** |
|-|:-:|:-:|
| **Requesting Self-account Data** | _Returns Public + Private Data_ | _Returns Public Data_ |
| **Requesting Other-account Data** | _Not Allowed_ | _Returns Public Data_ |

<br/>

* [Get Account](file.md) : `GET /api/1/account/{accountId}`
* [List Orders](file.md) : `GET /api/1/account/{accountId}/orders`
* [Get Order](file.md) : `GET /api/1/order/{orderId}`
* [List Trades](file.md) : `GET /api/1/order/{orderId}/trades`
* [Get Trade](file.md) : `GET /api/1/order/{orderId}/trade/{tradeId}`
* [List Balances](file.md) : `GET /api/1/account/{accountId}/balances`
* [Get Balance](file.md) : `GET /api/1/account/{accountId}/balance/{currency}`
* [List Deposits](file.md) : `GET /api/1/account/{accountId}/balance/{currency}/deposits`
* [Get Deposit](file.md) : `GET /api/1/deposit/{depositId}`
* [Get Deposit Address](file.md) : `GET /api/1/private/account/{accountId}/balance/{currency}/getDepositAddress`
* [List Withdrawals](file.md) : `GET /api/1/account/{accountId}/balance/{currency}/withdrawals`
* [Get Withdrawal](file.md) : `GET /api/1/withdrawal/{withdrawalId}`
* [List Transfers](file.md) : `GET /api/1/account/{accountId}/balance/{currency}/transfers`
* [Get Transfer](file.md) : `GET /api/1/account/{accountId}/transfer/{transferId}`
* [List History](file.md) : `GET /api/1/account/{accountId}/balance/{currency}/history`

## Private Endpoints where Authentication is Required

These endpoints always require authentication.

* [Create New Order](file.md) : `POST /api/1/private/account/{accountId}/orders/add`
* [Cancel Existing Order](file.md) : `POST /api/1/private/account/{accountId}/orders/{orderId}/cancel`
* [Transfer Between Accounts](file.md) : `POST /api/1/private/account/{accountId}/balance/{currency}/requestTransfer`
* [Create Withdrawal](file.md) : `POST /api/1/private/account/{accountId}/balance/{currency}/requestCryptoWithdrawal`

## Authentication

Hawk authentication descriptions

```
key = ...
secret = ...

Example Request
```

* Link to spec
* Link to JS client
* Link to Node client
* Link to Python client
* Link to Java client
* Link to Objective C client
* Link to Postman

## Error Responses

If the request results in an error, the HTTP response code will be something other than `200`. In addition, the response body will contain a JSON object with the error details. Example:

```json
{
    "statusCode": 400,
    "error": "Bad Request",
    "message": "INSUFFICIENT_BALANCE"
}
```