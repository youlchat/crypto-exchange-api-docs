[Skip to main content](#__docusaurus_skipToContent_fallback)

# Get Union Config

Rate limits: 1 time/1s (uid)

### Description ​

Get API for union margin configuration parameters (Liability Initial Margin Rate, Liability Maintenance Margin Rate,
Personal Liability Limit, Personal Liability Limit Ratio)

### HTTP Request ​

- GET /api/v2/mix/account/union-config

Request

```codeBlockLines_M058
curl "https://api.bitget.com/api/v2/mix/account/union-config" \   -H "ACCESS-KEY:*******" \   -H "ACCESS-SIGN:*" \   -H "ACCESS-PASSPHRASE:*" \   -H "ACCESS-TIMESTAMP:1659076670000" \   -H "locale:en-US" \   -H "Content-Type: application/json" 
```

 

### Request Parameters ​

无

Response

```codeBlockLines_M058
{  "code": "00000",  "msg": "success",  "requestTime": 1627293357336,  "data": {    "imr": "0.1",    "mmr": "0.05",    "individualLimit": "10000",    "individualLimitRatio": "0.8"  }}
```

 

### Response Parameters ​

| Parameter | Type | Description |
| --- | --- | --- |
| imr | String | Liability Initial Margin Rate  Decimal format. Fixed value: 0.1 |
| mmr | String | Liability Maintenance Margin Rate  Decimal format. Fixed value: 0.05 |
| individualLimit | String | Personal Liability Limit  Unit: USDT |
| individualLimitRatio | String | Personal Liability Limit Ratio  Decimal format. E.g., 0.8 represents 80% |

### How was your Reading Experience with us?

★

★

★

★

★

Feedback