[Skip to main content](#__docusaurus_skipToContent_fallback)

# Get Elite Product

Copy Page

# Get Elite Product

### Description ​

Query On-Chain Selected Product List

### HTTP Request ​

- GET /api/v3/earn/elite-product
- Rate limit:  5/sec/UID
- Permission: UTA mgt. (read)

Request

```codeBlockLines_M058
curl "https://api.bitget.com/api/v3/earn/elite-product" \   -H "ACCESS-KEY:*******" \   -H "ACCESS-SIGN:*" \   -H "ACCESS-PASSPHRASE:*" \   -H "ACCESS-TIMESTAMP:1659076670000" \   -H "locale:en-US" \   -H "Content-Type: application/json" 
```

 

### Request Parameters ​

N/A

Response

```codeBlockLines_M058
{  "code": "00000",  "msg": "success",  "requestTime": 1774530922891,  "data": [    {      "productId": "1216935633797513220",      "coin": "BGUSD",      "minApr": "4.00",      "maxApr": "4.00",      "subscriptionCoinList": [        {          "subscriptionCoin": "USDC",          "precision": "8",          "feeRate": "0",          "exchangeRate": "1"        },        {          "subscriptionCoin": "USDT",          "precision": "8",          "feeRate": "0",          "exchangeRate": "0.99963927"        }      ],      "sellOut": "NO"    },    {      "productId": "1216935633797513219",      "coin": "BGBTC",      "minApr": "0.80",      "maxApr": "0.80",      "subscriptionCoinList": [        {          "subscriptionCoin": "BTC",          "precision": "",          "feeRate": "0",          "exchangeRate": "1"        }      ],      "sellOut": "NO"    },    {      "productId": "1216935633797513218",      "coin": "BGSOL",      "minApr": "5.93",      "maxApr": "5.93",      "subscriptionCoinList": [        {          "subscriptionCoin": "SOL",          "precision": "",          "feeRate": "0",          "exchangeRate": "1.14251924"        }      ],      "sellOut": "NO"    }  ]}
```

 

### Response Parameters ​

| Parameter | Type | Comments |
| --- | --- | --- |
| productId | String | Product ID |
| coin | String | Coin name |
| minApr | String | Minimum APR,  in percentage format, e.g. 1.50 means 1.5% |
| maxApr | String | Maximum APR,  in percentage format, e.g. 1.50 means 1.5% |
| subscriptionCoinList | List < Object > | List of subscription coins |
| > subscriptionCoin | String | Subscription coin |
| > precision | String | Subscription precision,  positive integer. 1 means 1 decimal place |
| > feeRate | String | Fee rate |
| > exchangeRate | String | Exchange rate,  in decimal format |
| sellOut | String | Whether sold out:  YES Sold out  NO Not sold out |

### How was your Reading Experience with us?

★

★

★

★

★

Feedback