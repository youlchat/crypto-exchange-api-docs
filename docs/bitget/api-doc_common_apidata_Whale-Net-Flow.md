[Skip to main content](#__docusaurus_skipToContent_fallback)

# Get Spot Whale Net Flow Data

Rate limit: 1 req/s (IP)

### Description ​

Get spot fund flow

### HTTP Request ​

- GET /api/v2/spot/market/whale-net-flow

Request Example

```codeBlockLines_M058
curl "https://api.bitget.com/api/v2/spot/market/fund-flow?symbol=BTCUSDT"
```

 

### Request Parameters ​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| symbol | String | Yes | Trading pair |

Response Example

```codeBlockLines_M058
{    "code": "00000",    "msg": "success",    "requestTime": 1656589586807,    "data": [        {            "volume": "-1.1",            "date": "1713942000000"        },        {            "volume": "-1.1",            "date": "1713942000000"        },        {            "volume": "-1.1",            "date": "1713942000000"        },        {            "volume": "-1.1",            "date": "1713942000000"        },        {            "volume": "-1.1",            "date": "1713942000000"        }    ]}
```

 

### Response Parameters ​

| Parameter | Type | Description |
| --- | --- | --- |
| volume | String | Whale buy sell volume |
| date | String | Millseconds time |

### How was your Reading Experience with us?

★

★

★

★

★

Feedback