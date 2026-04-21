[Skip to main content](#__docusaurus_skipToContent_fallback)

# Get Single Account

Frequency limit: 10 times/1s (uid)

### Description ​

Get account details with the given 'marginCoin' and 'productType'

### HTTP Request ​

- GET /api/v2/mix/account/account

Request Example

```codeBlockLines_M058
curl "https://api.bitget.com/api/v2/mix/account/account?symbol=btcusdt&productType=USDT-FUTURES&marginCoin=usdt" \   -H "ACCESS-KEY:*******" \   -H "ACCESS-SIGN:*" \   -H "ACCESS-PASSPHRASE:*" \   -H "ACCESS-TIMESTAMP:1659076670000" \   -H "locale:en-US" \   -H "Content-Type: application/json" 
```

 

### Request Parameters ​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| symbol | String | Yes | Trading pair |
| productType | String | Yes | Product type  USDT-FUTURES USDT-M Futures  COIN-FUTURES Coin-M Futures  USDC-FUTURES USDC-M Futures |
| marginCoin | String | Yes | Margin coin |

Response Example

```codeBlockLines_M058
{  "code": "00000",  "msg": "success",  "requestTime": 1766991729861,  "data": {    "marginCoin": "USDT",    "locked": "0",    "available": "-4500.10469626",    "crossedMaxAvailable": "82755.86971252",    "isolatedMaxAvailable": "82755.86971252",    "maxTransferOut": "0",    "accountEquity": "-4767.74182959",    "usdtEquity": "-4767.7418295954693173",    "btcEquity": "-0.0530992998208352",    "crossedRiskRate": "0.002850528048353",    "crossedMarginLeverage": 14,    "isolatedLongLever": 14,    "isolatedShortLever": 14,    "marginMode": "crossed",    "posMode": "hedge_mode",    "unrealizedPL": "-267.6371333333333385",    "coupon": "0",    "crossedUnrealizedPL": "-19.4814333333333385",    "isolatedUnrealizedPL": "",    "grant": "0",    "assetMode": "union",    "isolatedMargin": null,    "crossedMargin": null  }}
```

 

### Response Parameters ​

| Parameter | Type | Description |
| --- | --- | --- |
| > marginCoin | String | Margin coin |
| > locked | String | Locked quantity (margin coin). Lockup will be triggered when there is a position to be closed. |
| > available | String | Available quantity in the account |
| > crossedMaxAvailable | String | Maximum available balance to open positions under the cross margin mode (margin coin) |
| > isolatedMaxAvailable | String | Maximum available balance to open positions under the isolated margin mode (margin coin) |
| > maxTransferOut | String | Maximum transferable amount |
| > accountEquity | String | Account equity (margin coin), including unrealized PnL (based on mark price) |
| > usdtEquity | String | Account equity in USDT |
| > btcEquity | String | Account equity in BTC |
| > crossedRiskRate | String | Risk ratio in cross margin mode |
| > crossedMarginLeverage | String | Leverage in cross margin mode |
| > isolatedLongLever | String | Leverage of long positions in isolated margin mode |
| > isolatedShortLever | String | Leverage of short positions in isolated margin mode |
| > marginMode | String | Margin mode.  isolated – isolated margin mode;  crossed – cross margin mode |
| > posMode | String | Position mode  one_way_mode: one-way mode  hedge_mode: hedge mode |
| > unrealizedPL | String | Unrealized PnL |
| > coupon | String | Trading bonus |
| > crossedUnrealizedPL | String | unrealizedPL for croessed |
| > isolatedUnrealizedPL | String | unrealizedPL for isolated |
| > assetMode | String | Assets mode  union Multi-assets mode  single Single-assets mode |
| > grant | String | Futures Airdrop Voucher Amount |
| > isolatedMargin | String | Isolated Margin Occupied |
| > crossedMargin | String | Crossed Margin Occupied |

### How was your Reading Experience with us?

★

★

★

★

★

Feedback