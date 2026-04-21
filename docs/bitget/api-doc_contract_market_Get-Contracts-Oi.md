[Skip to main content](#__docusaurus_skipToContent_fallback)

# Get Contract OI Limit

Rate Limit: 10 req/sec/IP

### Description ​

Interface is used to get future contract OI Limit.

### HTTP Request ​

- GET /api/v2/mix/market/oi-limit

Request Example

```codeBlockLines_M058
curl "https://api.bitget.com/api/v2/mix/market/oi-limit?productType=usdt-futures&symbol=BTCUSDT"
```

 

### Request Parameters ​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| symbol | String | No | Trading pair, based on the symbolName, i.e. BTCUSDT |
| productType | String | Yes | Product type  USDT-FUTURES USDT-M Futures  COIN-FUTURES Coin-M Futures  USDC-FUTURES USDC-M Futures |

Response Example

```codeBlockLines_M058
{    "code": "00000",    "msg": "success",    "requestTime": 1741596239587,    "data": [        {            "symbol": "BTCUSDT",            "notionalValue": "100000",            "totalNotionalValue": "200000"        },        {            "symbol": "BCHUSDT",            "notionalValue": "100000",            "totalNotionalValue": "200000"        }    ]}
```

 

### Response Parameters ​

| Parameter | Type | Description |
| --- | --- | --- |
| > symbol | String | Product name |
| > notionalValue | String | Individual User Position Notional Value |
| > totalNotionalValue | String | Sub-account and Main-account Position Notional Value |

### How was your Reading Experience with us?

★

★

★

★

★

Feedback