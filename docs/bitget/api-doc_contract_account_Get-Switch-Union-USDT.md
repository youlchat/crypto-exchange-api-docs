[Skip to main content](#__docusaurus_skipToContent_fallback)

# Get Switch Union USDT

Rate limits: 1 time/1s (uid)

### Description ​

Get USDT quota for switching from union margin to single margin

### HTTP Request ​

- GET /api/v2/mix/account/switch-union-usdt

Request

```codeBlockLines_M058
curl "https://api.bitget.com/api/v2/mix/account/switch-union-usdt" \   -H "ACCESS-KEY:*******" \   -H "ACCESS-SIGN:*" \   -H "ACCESS-PASSPHRASE:*" \   -H "ACCESS-TIMESTAMP:1659076670000" \   -H "locale:en-US" \   -H "Content-Type: application/json" 
```

 

### Request Parameters ​

无

Response Example

```codeBlockLines_M058
{  "code": "00000",  "msg": "success",  "requestTime": 1695809161807,  "data": {    "usdtAmount": "1"  }}
```

 

### Response Parameters ​

| Parameter | Type | Description |
| --- | --- | --- |
| usdtAmount | String | USDT quota required for account mode switching  Unit: USDT |

### How was your Reading Experience with us?

★

★

★

★

★

Feedback