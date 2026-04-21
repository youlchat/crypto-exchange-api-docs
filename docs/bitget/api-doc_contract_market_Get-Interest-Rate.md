[Skip to main content](#__docusaurus_skipToContent_fallback)

# Get Interest rate history

Frequency limit:5 times/1s (IP)

### Description ​

Get Interest rate history

### HTTP Request ​

- GET /api/v2/mix/market/union-interest-rate-history

Request Example

```codeBlockLines_M058
curl "https://api.bitget.com/api/v2/mix/market/union-interest-rate-history?coin=USDT"
```

 

### Request Parameters ​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| coin | String | Yes | Coin asset |

Response Example

```codeBlockLines_M058
{    "code": "00000",    "msg": "success",    "requestTime": 1725948522731,    "data": {        "coin": "USDT",        "historyInterestRateList": [            {                "ts": "1723533015946",                "annualInterestRate": "0.02555",                "dailyInterestRate": "0.00007"            },            {                "ts": "1723446615946",                "annualInterestRate": "0.02555",                "dailyInterestRate": "0.00007"            },            {                "ts": "1723360215946",                "annualInterestRate": "0.02555",                "dailyInterestRate": "0.00007"            }        ]    }}
```

 

### Response Parameters ​

| Parameter | Type | Description |
| --- | --- | --- |
| coin | String | Assets |
| historyInterestRateList | List | History Interest list |
| > annualInterestRate | String | Annual interest rate |
| > dailyInterestRate | String | Daily interest rate |
| > ts | String | Interest time |

### How was your Reading Experience with us?

★

★

★

★

★

Feedback