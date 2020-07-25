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

* [Get User](Get-User.md) : `GET /api/1/user/{userId}`
* [Get Accounts](Get-Accounts.md) : `GET /api/1/user/{userId}/accounts`

**Market Data**

* [Get Inventory](Get-Inventory.md) : `GET /api/1/inventory`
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

* [Get Account](Get-Account.md) : `GET /api/1/account/{accountId}`
* [Get Order](Get-Order.md) : `GET /api/1/order/{orderId}`
* [Get Orders](Get-Orders.md) : `GET /api/1/account/{accountId}/orders`
* [Get Trade](Get-Trade.md) : `GET /api/1/order/{orderId}/trade/{tradeId}`
* [Get Trades](Get-Trades.md) : `GET /api/1/order/{orderId}/trades`
* [Get Balance](Get-Balance.md) : `GET /api/1/account/{accountId}/balance/{currency}`
* [Get Balances](Get-Balances.md) : `GET /api/1/account/{accountId}/balances`
* [Get Transfer](Get-Transfer.md) : `GET /api/1/account/{accountId}/transfer/{transferId}`
* [Get Transfers](Get-Transfers.md) : `GET /api/1/account/{accountId}/balance/{currency}/transfers`
* [Get Withdrawal](Get-Withdrawal.md) : `GET /api/1/withdrawal/{withdrawalId}`
* [Get Withdrawals](Get-Withdrawals.md) : `GET /api/1/account/{accountId}/balance/{currency}/withdrawals`
* [Get Deposit](Get-Deposit.md) : `GET /api/1/deposit/{depositId}`
* [Get Deposits](Get-Deposits.md) : `GET /api/1/account/{accountId}/balance/{currency}/deposits`
* [List History](List-History.md) : `GET /api/1/account/{accountId}/balance/{currency}/history`

## Private Endpoints where Authentication is Required

These endpoints always require authentication.

* [Create New Order](Create-New Order.md) : `POST /api/1/private/account/{accountId}/orders/add`
* [Cancel Existing Order](Cancel-Existing Order.md) : `POST /api/1/private/account/{accountId}/orders/{orderId}/cancel`
* [Create Withdrawal](Create-Withdrawal.md) : `POST /api/1/private/account/{accountId}/balance/{currency}/requestCryptoWithdrawal`
* [Transfer Between Accounts](Transfer-Between Accounts.md) : `POST /api/1/private/account/{accountId}/balance/{currency}/requestTransfer`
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

The requests are signed with the [Hawk Authentication Protocol](HAWK-Authentication-Protocol), it signs both the header & payload. It should be included in the header like the following example:

```
GET /api/1/user/33/accounts HTTP/1.1
Host: qutla.com:443
Authorization: Hawk id="werxhqb98rpaxn39848xrunpaw3489ruxnpa98w4rxn", ts="1594864392", nonce="j4h3g2", mac="4S14i48K66Nai6mj5nfBuHrz3CwNy7cmfJk21Oq1y64="
```

## Error Responses

If the request results in an error, the HTTP response code will be something other than `200`. In addition, the response body will contain a JSON object with the error details. Example:

```json
{
    "statusCode": 400,
    "error": "Bad Request",
    "message": "INSUFFICIENT_BALANCE"
}
```