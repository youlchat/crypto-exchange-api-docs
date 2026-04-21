[Skip to main content](#__docusaurus_skipToContent_fallback)

# Get Spot 24H Net Capital Inflow Info

Rate limit: 1 req/s (IP)

### Description ​

Get Spot 24H Net Capital Inflow Info

### HTTP Request ​

- GET /api/v2/spot/market/fund-net-flow

Request Example

```codeBlockLines_M058
curl "https://api.bitget.com/api/v2/spot/market/fund-net-flow?symbol=BTCUSDT"
```

 

### Request Parameters ​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| symbol | String | Yes | Trading pair |

Response Example

```codeBlockLines_M058
{    "code": "00000",    "msg": "success",    "requestTime": 1656589586807,    "data": [        {            "netFlow": "-1.1",            "ts": "1713942000000"        },        {            "netFlow": "-1.1",            "ts": "1713942000000"        },        {            "netFlow": "-1.1",            "ts": "1713942000000"        },        {            "netFlow": "-1.1",            "ts": "1713942000000"        },        {            "netFlow": "-1.1",            "ts": "1713942000000"        }    ]}
```

 

### Response Parameters ​

| Parameter | Type | Description |
| --- | --- | --- |
| netFlow | String | Whale fund net flow |
| ts | String | Millseconds time |

### How was your Reading Experience with us?

★

★

★

★

★

Feedback