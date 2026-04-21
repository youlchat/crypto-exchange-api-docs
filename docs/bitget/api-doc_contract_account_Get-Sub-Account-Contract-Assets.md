[Skip to main content](#__docusaurus_skipToContent_fallback)

# Get Subaccount Assets

Frequency limit: 1 time/10s (uid)

### Description ​

Query the contract asset information of all sub-accounts. ND Brokers are not allowed to call this endpoint

### HTTP Request ​

- GET /api/v2/mix/account/sub-account-assets

Request Example

```codeBlockLines_M058
curl "https://api.bitget.com/api/v2/mix/account/sub-account-assets?productType=USDT-FUTURES" \   -H "ACCESS-KEY:*******" \   -H "ACCESS-SIGN:*" \   -H "ACCESS-PASSPHRASE:*" \   -H "ACCESS-TIMESTAMP:1659076670000" \   -H "locale:en-US" \   -H "Content-Type: application/json"
```

 

### Request Parameters ​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| productType | String | Yes | Product type  USDT-FUTURES USDT-M Futures  COIN-FUTURES Coin-M Futures  USDC-FUTURES USDC-M Futures |

Response Example

```codeBlockLines_M058
{  "code": "00000",  "msg": "success",  "requestTime": 1767781062372,  "data": [    {      "userId": 1234567890,      "assetList": [        {          "marginCoin": "USDT",          "locked": "0",          "available": "0",          "crossedMaxAvailable": "0",          "isolatedMaxAvailable": "0",          "maxTransferOut": "0",          "accountEquity": "0",          "usdtEquity": "0",          "btcEquity": "0",          "unrealizedPL": "0",          "coupon": null,          "crossedUnrealizedPL": null,          "isolatedUnrealizedPL": null,          "grant": null,          "assetMode": null,          "isolatedMargin": null,          "crossedMargin": null        }      ]    },    {      "userId": 1234567890,      "assetList": [        {          "marginCoin": "USDT",          "locked": "0",          "available": "0",          "crossedMaxAvailable": "0",          "isolatedMaxAvailable": "0",          "maxTransferOut": "0",          "accountEquity": "0",          "usdtEquity": "0",          "btcEquity": "0",          "unrealizedPL": "0",          "coupon": null,          "crossedUnrealizedPL": null,          "isolatedUnrealizedPL": null,          "grant": null,          "assetMode": null,          "isolatedMargin": null,          "crossedMargin": null        }      ]    }  ]}
```

 

### Response Parameters ​

| Parameter | Type | Description |
| --- | --- | --- |
| > userId | String | Sub account userId |
| > assetList | String | Collection of all futures assets under sub-accounts |
| > > marginCoin | String | Margin coin |
| > > locked | String | Locked quantity (margin coin) |
| > > available | String | Available quantity in the account |
| > > crossedMaxAvailable | String | Maximum available balance to open positions under the cross margin mode (margin coin) |
| > > isolatedMaxAvailable | String | Maximum available balance to open positions under the isolated margin mode (margin coin) |
| > > maxTransferOut | String | Maximum transferable amount |
| > > equity | String | Account equity (margin coin) |
| > > usdtEquity | String | Account equity in USDT |
| > > btcEquity | String | Account equity in BTC |
| > > unrealizedPL | String | PnL of open positions |
| > > coupon | String | Trading bonus |
| > > crossedUnrealizedPL | String | unrealizedPL for croessed |
| > > isolatedUnrealizedPL | String | unrealizedPL for isolated |
| > > assetMode | String | Assets mode  union Multi-assets mode  single Single-assets mode |
| > > grant | String | Futures Airdrop Voucher Amount |
| > > isolatedMargin | String | Isolated Margin Occupied |
| > > crossedMargin | String | Crossed Margin Occupied |

### How was your Reading Experience with us?

★

★

★

★

★

Feedback