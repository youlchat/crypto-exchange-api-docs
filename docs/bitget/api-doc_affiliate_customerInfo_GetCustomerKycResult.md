[Skip to main content](#__docusaurus_skipToContent_fallback)

# Get Agent Customer Kyc Result

- Rate limit: 10/sec/UID

### Description ​

- startTime and endTime should be both set or both left blank
- It will return yesterday's KYC or KYB data(00:00-23:59UTC+8) by default if there is no startTime/endTimeset.
- Data update frequency: 5 minutes

### HTTP Request ​

- GET /api/v2/broker/customer-kyc-result

Request Example

```codeBlockLines_M058
curl  "https://api.bitget.com/api/v2/broker/customer-kyc-result?uid=3125195374&startTime=1694016000000&endTime=1694332799000" \  -H "ACCESS-KEY:your apiKey" \  -H "ACCESS-SIGN:*" \  -H "ACCESS-PASSPHRASE:*" \  -H "ACCESS-TIMESTAMP:1659076670000" \  -H "locale:zh-CN" \  -H "Content-Type: application/json" \
```

 

### Request Parameters ​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| startTime | String | No | Start time, maximum range of 90 days |
| endTime | String | No | End time, maximum range of 90 days. |
| idLessThan | String | No | Retrieve data before this endId |
| limit | String | No | Limit number of data(default 100,max 1000) |
| uid | String | No | UID |
| showSub | String | No | Whether to Display Subordinate User Information of Direct Clients  yes : Yes  no : No |

Response Example

```codeBlockLines_M058
{  "code": "00000",  "msg": "success",  "requestTime": 163123213132,  "data": {    "userList": [      {        "uid": "435435345",        "kycResult": "passed"      }    ],    "endId": "435435345"  }}
```

 

### Response Parameters ​

| Parameter | Type | Description |
| --- | --- | --- |
| uid | String | UID |
| kycResult | String | KYC or KYB result  passed  not_passed |
| endId | String | The last userID on the page |

### How was your Reading Experience with us?

★

★

★

★

★

Feedback