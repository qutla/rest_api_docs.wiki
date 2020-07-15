#### Definitions

* **User Profile** / `userId`: This is a top-level object.
* **Account** / `accountId`: All financial properties and activities belong to an **account**. There is no default **account**, it always has to be explicitly identified if needed.
* **Market** / `marketName`: Is a market where two assets are exchanged, an example value for `marketName` would be "_btc_usdt_".
* **Base Currency** / `baseCurrency`: The asset being sold or bought in a **market**.
* **Quote Currency** / `quoteCurrency`: The asset used to set the price of the **base currency**.
* **Order** / `orderId`: A request to buy or sell an asset.
* **Gloss**: An optional comment that can be submitted with an order, it's intended to be publicly viewable.
* **Trade** / `tradeId`: The resulting exchange of an asset between two **orders** that are a match for each other, it will always be related to two **orders**. An **order** however, can have any number of trades (including zero).
* **Balance** / `currency`: The amount of currency that a specific **account** holds, an example value for `currency` would be "_btc_".
* **Deposit** / `depositId`: A deposit of an asset from outside the exchange into an **account**.
* **Withdrawal** / `withdrawalId`: A withdrawal of an asset from an **account** to a destination outside the exchange.
* **History**: All events that change a **balance**.

#### Relationship Diagram

<p align="center">
    <img alt="Relationships diagram" width="600" src="https://user-images.githubusercontent.com/67799611/87478511-904f4500-c632-11ea-8a09-e38baee65e34.png">
</p>

#### Endpoint Types

* [Open Endpoints](#open-endpoints)
* [Open Endpoints where Authentication is Optional](#open-endpoints-where-authentication-is-optional)
* [Private Endpoints where Authentication is Required](#private-endpoints-where-authentication-is-required)

## Open Endpoints

These are endpoints that provide public data.

* [Description](file.md) : `GET /api/1/inventory`
* [Description](file.md) : `GET /api/1/supportCaseTypes`
* [Description](file.md) : `GET /api/1/account/{accountId}`
* [Description](file.md) : `GET /api/1/deposit/{depositId}`
* [Description](file.md) : `GET /api/1/order/{orderId}`
* [Description](file.md) : `GET /api/1/user/{userId}`
* [Description](file.md) : `GET /api/1/withdrawal/{withdrawalId}`
* [Description](file.md) : `GET /api/1/account/{accountId}/balances`
* [Description](file.md) : `GET /api/1/account/{accountId}/orders`
* [Description](file.md) : `GET /api/1/order/{orderId}/trades`
* [Description](file.md) : `GET /api/1/user/{userId}/accounts`
* [Description](file.md) : `GET /api/1/account/{accountId}/balance/{currency}`
* [Description](file.md) : `GET /api/1/account/{accountId}/transfer/{transferId}`
* [Description](file.md) : `GET /api/1/order/{orderId}/trade/{tradeId}`
* [Description](file.md) : `GET /api/1/private/account/{accountId}/apiKey`
* [Description](file.md) : `GET /api/1/private/account/{accountId}/readApiKeyRules`
* [Description](file.md) : `GET /api/1/private/user/{userId}/read2faRules`
* [Description](file.md) : `GET /api/1/private/user/{userId}/support`
* [Description](file.md) : `GET /api/1/account/{accountId}/balance/{currency}/deposits`
* [Description](file.md) : `GET /api/1/account/{accountId}/balance/{currency}/withdrawals`
* [Description](file.md) : `GET /api/1/account/{accountId}/balance/{currency}/transfers`
* [Description](file.md) : `GET /api/1/account/{accountId}/balance/{currency}/history`
* [Description](file.md) : `GET /api/1/private/user/{userId}/support/{supportCaseId}`
* [Description](file.md) : `GET /api/1/private/account/{accountId}/balance/{currency}/getDepositAddress`
* [Description](file.md) : `POST /api/1/user/checkResetPasswordToken`
* [Description](file.md) : `POST /api/1/user/login`
* [Description](file.md) : `POST /api/1/user/register`
* [Description](file.md) : `POST /api/1/user/resetPassword`
* [Description](file.md) : `POST /api/1/user/resetPasswordRequest`
* [Description](file.md) : `POST /api/1/private/user/logout`
* [Description](file.md) : `POST /api/1/private/account/{accountId}/updateApiKeyRules`
* [Description](file.md) : `POST /api/1/private/account/{accountId}/generateApiKey`
* [Description](file.md) : `POST /api/1/private/account/{accountId}/changePublicAccountName`
* [Description](file.md) : `POST /api/1/private/account/{accountId}/changePrivateAccountName`
* [Description](file.md) : `POST /api/1/private/account/{accountId}/deleteApiKey`
* [Description](file.md) : `POST /api/1/private/user/{userId}/level2Verification`
* [Description](file.md) : `POST /api/1/private/user/{userId}/level1Verification`
* [Description](file.md) : `POST /api/1/private/user/{userId}/disable2fa`
* [Description](file.md) : `POST /api/1/private/user/{userId}/generate2fa`
* [Description](file.md) : `POST /api/1/private/user/{userId}/updateDisplayName`
* [Description](file.md) : `POST /api/1/private/user/{userId}/editBanner`
* [Description](file.md) : `POST /api/1/private/user/{userId}/editAvatar`
* [Description](file.md) : `POST /api/1/private/user/{userId}/updateBio`
* [Description](file.md) : `POST /api/1/private/user/{userId}/updatePassword`
* [Description](file.md) : `POST /api/1/private/user/{userId}/activate2fa`
* [Description](file.md) : `POST /api/1/private/user/{userId}/update2faRules`
* [Description](file.md) : `POST /api/1/private/user/{userId}/updateLevel1Verification`
* [Description](file.md) : `POST /api/1/private/account/{accountId}/orders/add`
* [Description](file.md) : `POST /api/1/private/user/{userId}/support/create`
* [Description](file.md) : `POST /api/1/private/user/{userId}/account/create`
* [Description](file.md) : `POST /api/1/private/account/{accountId}/balance/{currency}/requestTransfer`
* [Description](file.md) : `POST /api/1/private/account/{accountId}/withdrawal/{withdrawalId}/confirmWith
drawal`
* [Description](file.md) : `POST /api/1/private/account/{accountId}/orders/{orderId}/cancel`
* [Description](file.md) : `POST /api/1/private/account/{accountId}/balance/{currency}/requestCryptoWithd
rawal`
* [Description](file.md) : `POST /api/1/private/account/{accountId}/withdrawal/{withdrawalId}/cancel`
* [Description](file.md) : `POST /api/1/private/user/{userId}/support/{supportCaseId}/update`


## Open Endpoints where Authentication is Optional

These are endpoints that provide public data. However, if authentication is provided, they will return additional data that is specific to the authenticated account. When authentication is provided, access is only allowed to data that belongs to the authenticated account.

## Private Endpoints where Authentication is Required

These endpoints always require authentication.

* [Show info](user/get.md) : `GET /api/user/`
* [Update info](user/put.md) : `PUT /api/user/`

## Authentication

Endpoints for viewing and manipulating the Accounts that the Authenticated User
has permissions to access.

* [Show Accessible Accounts](accounts/get.md) : `GET /api/accounts/`
* [Create Account](accounts/post.md) : `POST /api/accounts/`
* [Show An Account](accounts/pk/get.md) : `GET /api/accounts/:pk/`
* [Update An Account](accounts/pk/put.md) : `PUT /api/accounts/:pk/`
* [Delete An Account](accounts/pk/delete.md) : `DELETE /api/accounts/:pk/`

## Error Responses

If the request results in an error, the HTTP response code will be something other than `200`. In addition, the response body will contain a JSON object with the error details. Example:

```json
{
    "statusCode": 400,
    "error": "Bad Request",
    "message": "INSUFFICIENT_BALANCE"
}
```