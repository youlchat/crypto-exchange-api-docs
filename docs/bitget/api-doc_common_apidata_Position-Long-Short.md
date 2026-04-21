[Skip to main content](#__docusaurus_skipToContent_fallback)

# Get Futures Active Long Short Position Data

Rate limit: 1 req/s (IP)

### Description ​

Get Futures Active Long Short Position Data

### HTTP Request ​

- GET /api/v2/mix/market/position-long-short

Request Example

```codeBlockLines_M058
curl "https://api.bitget.com/api/v2/mix/market/position-long-short?symbol=BTCUSDT"
```

 

### Request Parameters ​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| symbol | String | Yes | Trading pair |
| period | String | No | - default:5m, support:  5m  15m  30m  1h  2h  4h  6h  12h  1d |

Response Example

```codeBlockLines_M058
{    "code": "00000",    "msg": "success",    "requestTime": 1656589586807,    "data": [        {            "longPositionRatio": "0.01",            "shortPositionRatio": "0.12",            "longShortPositionRatio": "1.2",            "ts": "1714020600000"        },        {            "longPositionRatio": "0.01",            "shortPositionRatio": "0.12",            "longShortPositionRatio": "1.2",            "ts": "1714020600000"        }    ]}
```

 

### Response Parameters ​

| Parameter | Type | Description |
| --- | --- | --- |
| longPositionRatio | String | Long Position Ratio |
| shortPositionRatio | String | Short Position Ratio |
| longShortPositionRatio | String | Long Short Position Ratio |
| ts | String | Millseconds time |

### How was your Reading Experience with us?

★

★

★

★

★

Feedback