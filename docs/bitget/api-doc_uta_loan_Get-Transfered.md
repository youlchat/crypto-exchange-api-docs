[Skip to main content](#__docusaurus_skipToContent_fallback)

# Get Transferred Quantity

Copy Page

# Get Transferred Quantity

### Description ​

Get Transferred Quantity

### HTTP Request ​

- GET /api/v3/ins-loan/transfered
- Rate limit:  3/sec/UID
- Permission: UTA mgt. (read)

Request

```codeBlockLines_M058
curl "https://api.bitget.com/api/v3/ins-loan/transfered?coin=USDT" \   -H "ACCESS-KEY:*******" \   -H "ACCESS-SIGN:*" \   -H "ACCESS-PASSPHRASE:*" \   -H "ACCESS-TIMESTAMP:1659076670000" \   -H "locale:en-US" \   -H "Content-Type: application/json" 
```

 

### Request Parameters ​

| Parameter | Type | Required | Comments |
| --- | --- | --- | --- |
| userId | String | No | User Id (Master account or sub-accounts) |
| coin | String | Yes | Coin |

Response

```codeBlockLines_M058
{  "code": "00000",  "msg": "success",  "requestTime": 1711697588556,  "data": {    "coin": "USDT",    "transfered": "1223",    "userId": "xxxxxxxxxx"  }}
```

 

### Response Parameters ​

| Parameter | Type | Comments |
| --- | --- | --- |
| coin | String | Coin name |
| transfered | String | Transferred quantity |
| userId | String | User Id |

### How was your Reading Experience with us?

★

★

★

★

★

Feedback