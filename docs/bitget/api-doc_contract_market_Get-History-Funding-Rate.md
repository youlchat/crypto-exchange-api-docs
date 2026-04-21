[Skip to main content](#__docusaurus_skipToContent_fallback)

# Get Historical Funding Rates

Frequency limit: 20 times/1s (IP)

### Description ​

Get the historical funding rate of the contract

### HTTP Request ​

- GET /api/v2/mix/market/history-fund-rate

Request Example

```codeBlockLines_M058
curl "https://api.bitget.com/api/v2/mix/market/history-fund-rate?symbol=BTCUSDT&productType=usdt-futures"
```

 

### Request Parameters ​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| symbol | String | Yes | Trading pair |
| productType | String | Yes | Product type  USDT-FUTURES USDT-M Futures  COIN-FUTURES Coin-M Futures  USDC-FUTURES USDC-M Futures |
| pageSize | String | No | Number of queries: Default: 20, maximum: 100. |
| pageNo | String | No | page number |

Response Example

```codeBlockLines_M058
{    "code": "00000",    "msg": "success",    "requestTime": 1695796546319,    "data": [        {            "symbol": "BTCUSDT",            "fundingRate": "0.0005",            "fundingTime": "1695776400000"        },        {            "symbol": "BTCUSDT",            "fundingRate": "0.000013",            "fundingTime": "1695715200000"        }    ]}
```

 

### Response Parameters ​

| Parameter | Type | Description |
| --- | --- | --- |
| > symbol | String | Trading pair name |
| > fundingRate | String | Funding rate |
| > fundingTime | String | Settlement time |

### How was your Reading Experience with us?

★

★

★

★

★

Feedback