[Skip to main content](#__docusaurus_skipToContent_fallback)

# Get Trade data support symbols

Rate limit: 1 req/1s (IP)

### Description ​

Get Trade data support symbols

### HTTP Request ​

- GET /api/v2/spot/market/support-symbols

Request Example

```codeBlockLines_M058
curl "https://api.bitget.com/api/v2/spot/market/support-symbols"
```

 

### Request Parameters ​

N/A

Response Example

```codeBlockLines_M058
{    "code": "00000",    "msg": "success",    "requestTime": 1656589586807,    "data": {        "spotList": ["BTCUSDT","ETHUSDT"],        "futureList": ["BTCUSDT","ETHUSDT"]    }}
```

 

### Response Parameters ​

| Parameter | Type | Description |
| --- | --- | --- |
| spotList | List | Spot data symbols |
| futureList | List | Futures data symbols |

### How was your Reading Experience with us?

★

★

★

★

★

Feedback