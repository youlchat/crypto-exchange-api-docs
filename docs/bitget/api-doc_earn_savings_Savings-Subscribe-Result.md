[Skip to main content](#__docusaurus_skipToContent_fallback)

# Savings Subscription Result

Frequency limit: 10c/1s (Uid)

### Description ​

Get savings subscription info

### HTTP Request ​

- GET  /api/v2/earn/savings/subscribe-result

Request Example

```codeBlockLines_M058
curl "https://api.bitget.com/api/v2/earn/savings/subscribe-result?orderId=123123&periodType=flexible" \  -H "ACCESS-KEY:your apiKey" \  -H "ACCESS-SIGN:*******" \  -H "ACCESS-PASSPHRASE:*****" \  -H "ACCESS-TIMESTAMP:1659076670000" \  -H "locale:en-US" \  -H "Content-Type: application/json"
```

 

### Request Parameters ​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| productId | String | Yes | Product ID |
| periodType | String | Yes | Period type  flexible flexible period  fixed fixed period |

Response Example

```codeBlockLines_M058
{    "code": "00000",    "msg": "success",    "requestTime": 1696752594890,    "data": {        "result": "success",        "msg": ""    }}
```

 

### Response Parameters ​

| Parameter | Type | Description |
| --- | --- | --- |
| result | String | Subscription result  success Success  fail Fail |
| msg | String | There will be an error message when the result is fail |

### How was your Reading Experience with us?

★

★

★

★

★

Feedback