[Skip to main content](#__docusaurus_skipToContent_fallback)

# Get Union Transfer Limits

Rate limits: 1 time/1s (uid)

### Description ​

Get union margin currency transfer limits

### HTTP Request ​

- GET /api/v2/mix/account/transfer-limits

Request

```codeBlockLines_M058
curl "https://api.bitget.com/api/v2/mix/account/transfer-limits" \   -H "ACCESS-KEY:*******" \   -H "ACCESS-SIGN:*" \   -H "ACCESS-PASSPHRASE:*" \   -H "ACCESS-TIMESTAMP:1659076670000" \   -H "locale:en-US" \   -H "Content-Type: application/json" 
```

 

### Request Parameters ​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| coin | String | Yes | Coin Name  E.g., BTC |

Response

```codeBlockLines_M058
{  "code": "00000",  "msg": "success",  "requestTime": 1627293357336,  "data": {    "coin": "BTC",    "maxTransferIn": "100"  }}
```

 

### Response Parameters ​

| Parameter | Type | Description |
| --- | --- | --- |
| coin | String | Coin Name |
| maxTransferIn | String | Maximum Transfer-in Quantity  Unit: coin |

### How was your Reading Experience with us?

★

★

★

★

★

Feedback