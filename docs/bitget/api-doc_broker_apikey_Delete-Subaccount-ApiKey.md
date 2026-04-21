[Skip to main content](#__docusaurus_skipToContent_fallback)

# Delete Subaccount ApiKey

Frequency limit:10 times/1s (User ID)

### Description ​

Only applicable for ND broker main-account

Delete ApiKey for the specified subaccount

### HTTP Request ​

- POST /api/v2/broker/manage/delete-subaccount-apikey

Request Example

```codeBlockLines_M058
curl -X POST "https://api.bitget.com/api/v2/broker/manage/delete-subaccount-apikey" \  -H "ACCESS-KEY:your apiKey" \  -H "ACCESS-SIGN:*" \  -H "ACCESS-PASSPHRASE:*" \  -H "ACCESS-TIMESTAMP:1659076670000" \  -H "locale:zh-CN" \  -H "Content-Type: application/json" \  -d '{"subUid": "xxxxxxx","apiKey": "xxxxxx"}'
```

 

### Request Parameters ​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| subUid | String | Yes | Sub account UID |
| apiKey | String | Yes | API Key |

Response Example

```codeBlockLines_M058
{    "code": "00000",    "msg": "success",    "requestTime": 1739774869632,    "data": "success"}
```

 

### Response Parameters ​

| Parameter | Type | Description |
| --- | --- | --- |
| data | String | success: delete successed |

### How was your Reading Experience with us?

★

★

★

★

★

Feedback