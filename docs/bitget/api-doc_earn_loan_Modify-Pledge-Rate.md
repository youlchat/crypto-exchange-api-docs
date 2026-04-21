[Skip to main content](#__docusaurus_skipToContent_fallback)

# Modify Pledge Rate

Frequency limit: 10c/1s (UID)

### Description ​

Withdraw or supplement collateral

### HTTP Request ​

- POST /api/v2/earn/loan/revise-pledge

Request Example

```codeBlockLines_M058
curl -X POST "https://api.bitget.com/api/v2/earn/loan/revise-pledge" \  -H "ACCESS-KEY:your apiKey" \  -H "ACCESS-SIGN:*******" \  -H "ACCESS-PASSPHRASE:*****" \  -H "ACCESS-TIMESTAMP:1659076670000" \  -H "locale:en-US" \  -H "Content-Type: application/json" \ -d '{    "orderId":"1",    "pledgeCoin":"USDT",    "reviseType":"OUT",    "amount":"1"}'
```

 

### Request Parameters ​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| orderId | String | Yes | Order ID |
| amount | String | Yes | Amount to withdraw or supplement |
| pledgeCoin | String | Yes | Pledge (Collateral) coin |
| reviseType | String | Yes | Repay Type  OUT : Withdraw collateral  IN supplement collateral |

Response example

```codeBlockLines_M058
{  "code": "00000",  "msg": "success",  "requestTime": 1684747525424,  "data": {    "loanCoin": "TRX",    "pledgeCoin": "USDT",    "afterPledgeRate": "60.5"  }}
```

 

### Response Parameters ​

| Parameter | Type | Description |
| --- | --- | --- |
| loanCoin | Loan coin |  |
| pledgeCoin | Pledge (Collateral) coin |  |
| afterPledgeRate | Pledge Rate Percentage after adjusted |  |

### How was your Reading Experience with us?

★

★

★

★

★

Feedback