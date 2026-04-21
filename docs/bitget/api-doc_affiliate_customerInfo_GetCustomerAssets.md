[Skip to main content](#__docusaurus_skipToContent_fallback)

# Get Agent Customer Assets List

- Rate limit: 10/sec/UID

### Description ​

- Data update frequency: 10 minutes

### HTTP Request ​

- POST /api/v2/broker/customer-asset

Request Example

```codeBlockLines_M058
curl -X POST "https://api.bitget.com/api/v2/broker/customer-asset" \  -H "ACCESS-KEY:your apiKey" \  -H "ACCESS-SIGN:*" \  -H "ACCESS-PASSPHRASE:*" \  -H "ACCESS-TIMESTAMP:1659076670000" \  -H "locale:zh-CN" \  -H "Content-Type: application/json" \  -d '{"pageNo": "1","pageSize":"500"}'
```

 

### Request Parameters ​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| pageNo | String | No | Page number |
| pageSize | String | No | Page size, 100 default, Max 500 |
| uid | String | No | UID |

Response Example

```codeBlockLines_M058
{  "code": "00000",  "msg": "success",  "requestTime": 163123213132,  "data": [    {      "balance": "1234",      "uid": "23423432",      "uTime": "23423423423",      "remark": "sub account exceed 5"    }  ]}
```

 

### Response Parameters ​

| Parameter | Type | Description |
| --- | --- | --- |
| uid | String | UID |
| balance | String | Account Balance |
| uTime | String | Account Last update Time |
| remark | String | When the user has too many sub-accounts, it prompts that there are too many sub-accounts and the account balance cannot be queried |

### How was your Reading Experience with us?

★

★

★

★

★

Feedback