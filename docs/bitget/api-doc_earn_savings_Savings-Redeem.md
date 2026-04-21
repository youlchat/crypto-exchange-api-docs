[Skip to main content](#__docusaurus_skipToContent_fallback)

# Redeem Savings

Frequency limit: 10c/1s (Uid)

### Description ​

Redeem savings

- The interval of each redeem should be more than 1min, or it would return error

### HTTP Request ​

- POST  /api/v2/earn/savings/redeem

Request Example

```codeBlockLines_M058
curl -X POST "https://api.bitget.com/api/v2/earn/savings/redeem" \  -H "ACCESS-KEY:your apiKey" \  -H "ACCESS-SIGN:*******" \  -H "ACCESS-PASSPHRASE:*****" \  -H "ACCESS-TIMESTAMP:1659076670000" \  -H "locale:en-US" \  -H "Content-Type: application/json" \  -d '{"periodType":"flexible","productId":"23123123","amount":"99999999"}'    
```

 

### Request Parameters ​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| productId | String | Yes | Product ID |
| orderId | String | No | Assets Order ID  get this for /assets orderId |
| periodType | String | Yes | Period type  flexible flexible period  fixed fixed period |
| amount | String | Yes | Subscribe amount |

Response Example

```codeBlockLines_M058
{    "code": "00000",    "msg": "success",    "requestTime": 1696751519392,    "data": {        "orderId": "123123123",        "status": "2000.000000"    }}
```

 

### Response Parameters ​

| Parameter | Type | Description |
| --- | --- | --- |
| orderId | String | Redemption successful order ID |
| status | String | order status |

### How was your Reading Experience with us?

★

★

★

★

★

Feedback