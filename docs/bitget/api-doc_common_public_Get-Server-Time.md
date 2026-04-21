[Skip to main content](#__docusaurus_skipToContent_fallback)

# Get Server Time

Frequency limit: 20 times/1s (IP)

### Description ​

Getting server time,Unix millisecond timestamp

### HTTP Request ​

- GET /api/v2/public/time

Request Example

```codeBlockLines_M058
curl "https://api.bitget.com/api/v2/public/time"
```

 

### Request Parameters ​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| N/A |  |  |  |

Response Example

```codeBlockLines_M058
{    "code": "00000",    "msg": "success",    "requestTime": 1688008631614,    "data": {        "serverTime": "1688008631614"    }}
```

 

### Response Parameters ​

| Parameter | Type | Description |
| --- | --- | --- |
| serverTime | String | Server time, Unix millisecond timestamp, e.g. 1690196141868 |

### How was your Reading Experience with us?

★

★

★

★

★

Feedback