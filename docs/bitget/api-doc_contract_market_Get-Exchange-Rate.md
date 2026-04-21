[Skip to main content](#__docusaurus_skipToContent_fallback)

# Get Interest Exchange Rate

Rate limit:5 requests/sec/IP

### Description ​

Get Interest exchange rate

### HTTP Request ​

- GET /api/v2/mix/market/exchange-rate

Request Example

```codeBlockLines_M058
curl "https://api.bitget.com/api/v2/mix/market/exchange-rate"
```

 

### Request Parameters ​

N/A

Response Example

```codeBlockLines_M058
{    "code": "00000",    "msg": "success",    "requestTime": 1725948315516,    "data": [        {            "coin": "BTC",            "exchangeRateList": [                {                    "tier": "1",                    "minAmount": "0",                    "maxAmount": "1000",                    "exchangeRate": "0.99"                },                {                    "tier": "2",                    "minAmount": "1000",                    "maxAmount": "5000",                    "exchangeRate": "0.98"                },                {                    "tier": "3",                    "minAmount": "5000",                    "maxAmount": "10000",                    "exchangeRate": "0.97"                },                {                    "tier": "4",                    "minAmount": "10000",                    "maxAmount": "50000",                    "exchangeRate": "0.96"                },                {                    "tier": "5",                    "minAmount": "50000",                    "maxAmount": "-1",                    "exchangeRate": "0.95"                }            ]        },        {            "coin": "ETH",            "exchangeRateList": [                {                    "tier": "1",                    "minAmount": "0",                    "maxAmount": "1000",                    "exchangeRate": "0.99"                },                {                    "tier": "2",                    "minAmount": "1000",                    "maxAmount": "5000",                    "exchangeRate": "0.98"                },                {                    "tier": "3",                    "minAmount": "5000",                    "maxAmount": "10000",                    "exchangeRate": "0.97"                },                {                    "tier": "4",                    "minAmount": "10000",                    "maxAmount": "50000",                    "exchangeRate": "0.96"                },                {                    "tier": "5",                    "minAmount": "50000",                    "maxAmount": "-1",                    "exchangeRate": "0.95"                }            ]        }    ]}
```

 

### Response Parameters ​

| Parameter | Type | Description |
| --- | --- | --- |
| coin | String | Assets |
| exchangeRateList | List | Tier exchange rate |
| > tier | String | Tier |
| > minAmount | String | Min |
| > maxAmount | String | Max  -1 means there is no limitation |
| > exchangeRate | String | Exchange rate |

### How was your Reading Experience with us?

★

★

★

★

★

Feedback