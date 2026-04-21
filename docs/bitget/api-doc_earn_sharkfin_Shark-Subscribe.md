[Skip to main content](#__docusaurus_skipToContent_fallback)

# Subscribe SharkFin

Frequency limit: 10c/1s (Uid)

### Description ​

Subscribe sharkfin

### HTTP Request ​

- POST  /api/v2/earn/sharkfin/subscribe

Request Example

```codeBlockLines_M058
curl -X POST "https://api.bitget.com/api/v2/earn/sharkfin/subscribe" \  -H "ACCESS-KEY:your apiKey" \  -H "ACCESS-SIGN:*******" \  -H "ACCESS-PASSPHRASE:*****" \  -H "ACCESS-TIMESTAMP:1659076670000" \  -H "locale:en-US" \  -H "Content-Type: application/json" \  -d '{"productId":"23123123","amount":"99999999"}'    
```

 

### Request Parameters ​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| productId | String | Yes | Product ID |
| amount | String | Yes | Subscription amount |

Response Example

```codeBlockLines_M058
{    "code": "00000",    "msg": "success",    "requestTime": 1696751519392,    "data": {        "orderId": "123123123",        "status": "2000.000000"    }}
```

 

### Response Parameters ​

| Parameter | Type | Description |
| --- | --- | --- |
| orderId | String | Order Id |
| status | String | Order status |

### How was your Reading Experience with us?

★

★

★

★

★

Feedback