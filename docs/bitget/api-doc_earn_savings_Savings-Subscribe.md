[Skip to main content](#__docusaurus_skipToContent_fallback)

# Subscribe Savings

Frequency limit: 10c/1s (Uid)

### Description ​

Subscribe savings

### HTTP Request ​

- POST  /api/v2/earn/savings/subscribe

Request Example

```codeBlockLines_M058
curl -X POST "https://api.bitget.com/api/v2/earn/savings/subscribe" \  -H "ACCESS-KEY:your apiKey" \  -H "ACCESS-SIGN:*******" \  -H "ACCESS-PASSPHRASE:*****" \  -H "ACCESS-TIMESTAMP:1659076670000" \  -H "locale:en-US" \  -H "Content-Type: application/json" \  -d '{"periodType":"flexible","productId":"23123123","amount":"99999999"}'    
```

 

### Request Parameters ​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| productId | String | Yes | Product ID |
| periodType | String | Yes | Period type  flexible flexible period  fixed fixed period |
| amount | String | Yes | Subscribe amount |

Response Example

```codeBlockLines_M058
{  "code": "00000",  "msg": "success",  "requestTime": 1748783837837,  "data": {    "orderId": "1313060074239184896"  }}
```

 

### Response Parameters ​

| Parameter | Type | Description |
| --- | --- | --- |
| orderId | String | Successful subscription order ID |

### How was your Reading Experience with us?

★

★

★

★

★

Feedback