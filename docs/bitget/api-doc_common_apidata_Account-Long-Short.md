[Skip to main content](#__docusaurus_skipToContent_fallback)

# Get Futures Active Long Short Account Data

Rate limit: 1 req/s (IP)

### Description ​

Get Futures Active Long Short Account Data

### HTTP Request ​

- GET /api/v2/mix/market/account-long-short

Request Example

```codeBlockLines_M058
curl "https://api.bitget.com/api/v2/mix/market/account-long-short?symbol=BTCUSDT"
```

 

### Request Parameters ​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| symbol | String | Yes | Trading pair |
| period | String | No | - default:5m, support:  5m  15m  30m  1h  2h  4h  6h  12h  1d |

Response Example

```codeBlockLines_M058
{    "code": "00000",    "msg": "success",    "requestTime": 1656589586807,    "data": [        {            "longAccountRatio": "0.01",            "shortAccountRatio": "0.12",            "longShortAccountRatio": "1.2",            "ts": "1714020600000"        },        {            "longAccountRatio": "0.01",            "shortAccountRatio": "0.12",            "longShortAccountRatio": "1.2",            "ts": "1714020600000"        }    ]}
```

 

### Response Parameters ​

| Parameter | Type | Description |
| --- | --- | --- |
| longAccountRatio | String | Long Account Ratio |
| shortAccountRatio | String | Short Account Ratio |
| longShortAccountRatio | String | Long Short Account Ratio |
| ts | String | Millseconds time |

### How was your Reading Experience with us?

★

★

★

★

★

Feedback