[Skip to main content](#__docusaurus_skipToContent_fallback)

# Create Broker Sub-Account

Copy Page

# Create Broker Sub-Account

### Description ​

### HTTP Request ​

- POST /api/v3/broker/create-sub
- Rate limit:  20/sec/UID
- Only the master account with a user type of ND Broker can call this API endpoint.

Request

```codeBlockLines_M058
curl -X POST "https://api.bitget.com/api/v3/broker/create-sub" \  -H "ACCESS-KEY:your apiKey" \  -H "ACCESS-SIGN:*" \  -H "ACCESS-PASSPHRASE:*" \  -H "ACCESS-TIMESTAMP:1659076670000" \  -H "locale:zh-CN" \  -H "Content-Type: application/json" \  -d '{"subaccountName": "hunterusers182114141","label":"hunterusersub21523121"}'
```

 

### Request Parameters ​

| Parameter | Type | Required | Comments |
| --- | --- | --- | --- |
| subaccountName | String | Yes | Sub-account username. |
| label | String | Yes | label  up to a maximum of 50 characters. |

Response

```codeBlockLines_M058
{  "code": "00000",  "msg": "success",  "requestTime": 1767148977459,  "data": {    "subUid": "12345678910",    "subaccountName": "",    "subaccountEmail": "hun****@broker",    "status": "normal",    "permList": [      "read",      "uta_spot_trade",      "uta_margin_trade",      "uta_contract_trade",      "transfer",      "withdraw",      "deposit"    ],    "label": "hunterusersub21523121",    "cTime": "1767148977593"  }}
```

 

### Response Parameters ​

| Parameter | Type | Comments |
| --- | --- | --- |
| subUid | String | Sub-account UID |
| subaccountName | String | Sub-account username |
| subaccountEmail | String | Sub-account email  -  by default a system-generated virtual email;  - if an email has been bound separately, the bound email will be displayed |
| status | String | Sub-account status:  normal  freeze |
| permList | String | Permission list  withdraw  transfer  spot_trade spot trading  contract_trade futures trading  margin_trade margin trading  deposit deposit permission |
| label | String | Label |
| cTime | String | Account creation time  - Unix timestamp in milliseconds |

### How was your Reading Experience with us?

★

★

★

★

★

Feedback