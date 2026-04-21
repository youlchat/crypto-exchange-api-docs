[Skip to main content](#__docusaurus_skipToContent_fallback)

# Adjust Position Margin

Rate limit: 5 req/sec/UID

### Description ​

Add or reduce the margin（ only for isolated margin mode ）

### HTTP Request ​

- POST /api/v2/mix/account/set-margin

Request Example

```codeBlockLines_M058
curl -X POST "https://api.bitget.com/api/v2/mix/account/set-margin" \   -H "ACCESS-KEY:*******" \   -H "ACCESS-SIGN:*" \   -H "ACCESS-PASSPHRASE:*" \   -H "ACCESS-TIMESTAMP:1659076670000" \   -H "locale:en-US" \   -H "Content-Type: application/json" \   -d '{"symbol": "btcusdt","productType": "USDT-FUTURES","marginCoin": "usdt","amount": "20","holdSide": "long"}'
```

 

### Request Parameters ​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| symbol | String | Yes | Trading pair |
| productType | String | Yes | Product type  USDT-FUTURES USDT-M Futures  COIN-FUTURES Coin-M Futures  USDC-FUTURES USDC-M Futures |
| marginCoin | String | Yes | Margin coin must be capitalized |
| holdSide | String | Yes | Position direction  long – long position; short – short position |
| amount | String | Yes | Margin amount, positive means increase, and negative means decrease |

Response Example

```codeBlockLines_M058
{    "code": "00000",    "data": "",    "msg": "success",    "requestTime": 1627293357336}
```

 

### Response Parameters ​

| Parameter | Type | Description |
| --- | --- | --- |
| code | String | ‘00000’: success; others:  fail |

### How was your Reading Experience with us?

★

★

★

★

★

Feedback