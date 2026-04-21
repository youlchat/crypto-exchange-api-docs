[Skip to main content](#__docusaurus_skipToContent_fallback)

# Get Current Funding Rate

Frequency limit: 20 times/1s (IP)

### Description ​

Get the current funding rate of the contract

### HTTP Request ​

- GET /api/v2/mix/market/current-fund-rate

Request Example

```codeBlockLines_M058
curl "https://api.bitget.com/api/v2/mix/market/current-fund-rate?symbol=BTCUSDT&productType=usdt-futures"
```

 

### Request Parameters ​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| symbol | String | No | Trading pair |
| productType | String | Yes | Product type  USDT-FUTURES USDT-M Futures  COIN-FUTURES Coin-M Futures  USDC-FUTURES USDC-M Futures |

Response Example

```codeBlockLines_M058
{  "code": "00000",  "msg": "success",  "requestTime": 1743054548546,  "data": [    {      "symbol": "BTCUSDT",      "fundingRate": "0.000068",      "fundingRateInterval": "8",      "nextUpdate": "1743062400000",      "minFundingRate": "-0.003",      "maxFundingRate": "0.003"    }  ]}
```

 

### Response Parameters ​

| Parameter | Type | Description |
| --- | --- | --- |
| > symbol | String | Trading pair name |
| > fundingRate | String | Current funding rates |
| > fundingRateInterval | String | Funding rate settlement period  Unit: hour. Enumeration values include 1, 2, 4, 8. 1 represents 1 hour, 2 represents 2 hours, and so on. |
| > nextUpdate | String | Next update time  Unix timestamp in milliseconds |
| > minFundingRate | String | Lower limit of funding rate  Returned in decimal form. 0.025 represents 2.5%. |
| > maxFundingRate | String | Upper limit of funding rate  Returned in decimal form. 0.025 represents 2.5%. |

### How was your Reading Experience with us?

★

★

★

★

★

Feedback