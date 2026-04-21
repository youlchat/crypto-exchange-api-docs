[Skip to main content](#__docusaurus_skipToContent_fallback)

# Cancel Plan Order

Frequency limit: 20 times/1s (UID)

### Description ​

Cancel Plan order

### HTTP Request ​

- POST /api/v2/spot/trade/cancel-plan-order

Request Example

```codeBlockLines_M058
curl -X POST "https://api.bitget.com/api/v2/spot/trade/cancel-plan-order" \  -H "ACCESS-KEY:your apiKey" \    -H "ACCESS-SIGN:*" \    -H "ACCESS-PASSPHRASE:*" \    -H "ACCESS-TIMESTAMP:1659076670000" \    -H "locale:en-US" \    -H "Content-Type: application/json" \    -d '{"orderId": "121211212122"}'
```

 

### Request Parameter ​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| orderId | String | No | Either 'orderId' or 'clientOid' is required. |
| clientOid | String | No | Either 'orderId' or 'clientOid' is required. |

Response Example

```codeBlockLines_M058
{    "code": "00000",    "msg": "success",    "requestTime": 1668134497496,    "data": {        "result":"success"    }}
```

 

### Response Parameter ​

| Parameter | Type | Description |
| --- | --- | --- |
| result | String | Result is success or failure |

### How was your Reading Experience with us?

★

★

★

★

★

Feedback