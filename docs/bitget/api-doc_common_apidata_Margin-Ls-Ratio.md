[Skip to main content](#__docusaurus_skipToContent_fallback)

# Get Leveraged long-short ratio Data

Frequency limit: 1 times/1s (IP)

### Description ​

The long-short position ratio for a specific coin in cross and isolated margin accounts.

### HTTP Request ​

- GET /api/v2/margin/market/long-short-ratio

Request Example

```codeBlockLines_M058
curl "https://api.bitget.com/api/v2/margin/market/long-short-ratio?symbol=BTCUSDT"
```

 

### Request Parameters ​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| symbol | String | Yes | Trading pair |
| period | String | No | Default: 24h , support:  24h  30d |
| coin | String | No | Base coin or quete coin, default: base coin |

Response Example

```codeBlockLines_M058
{    "code": "00000",    "msg": "success",    "requestTime": 1656589586807,    "data": [        {            "ts": "1713942000000",            "longShortRatio": "-0.96"        },        {            "ts": "1713942000000",            "longShortRatio": "-0.96"        }    ]}
```

 

### Response Parameters ​

| Parameter | Type | Description |
| --- | --- | --- |
| longShortRatio | String | long short ratio |
| ts | String | Millseconds time |

### How was your Reading Experience with us?

★

★

★

★

★

Feedback