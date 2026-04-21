[Skip to main content](#__docusaurus_skipToContent_fallback)

# Get Isolated margin borrowing ratio Data

Frequency limit: 1 times/1s (IP)

### Description ​

The ratio of borrowed amount in the base currency (left) and borrowed amount in the quote currency (right) in isolated margin accounts, converted to USDT.

### HTTP Request ​

- GET /api/v2/margin/market/isolated-borrow-rate

Request Example

```codeBlockLines_M058
curl "https://api.bitget.com/api/v2/margin/market/isolated-borrow-rate?symbol=BTCUSDT"
```

 

### Request Parameters ​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| symbol | String | Yes | Trading pair |
| period | String | No | Default: 24h , support:  24h  30d |

Response Example

```codeBlockLines_M058
{    "code": "00000",    "msg": "success",    "requestTime": 1656589586807,    "data": [        {            "ts": "1713942000000",            "borrowRate": "-0.96"        },        {            "ts": "1713942000000",            "borrowRate": "-0.96"        }    ]}
```

 

### Response Parameters ​

| Parameter | Type | Description |
| --- | --- | --- |
| borrowRate | String | borrow ratio |
| ts | String | Millseconds time |

### How was your Reading Experience with us?

★

★

★

★

★

Feedback