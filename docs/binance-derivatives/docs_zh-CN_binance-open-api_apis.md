[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

## API 1. Get user info ​

```codeBlockLines_aHhF
curl 'https://www.binanceapis.com/oauth-api/v1/user-info' \--header 'Authorization: Bearer {access_token}'
```

 

Parameters:

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| access_token | String | YES |  |

Response:

```codeBlockLines_aHhF
{  "code": "000000",  "message": null,  "data": {    "userId": "e10e20b7f20947e7bd206b15ce3dae90"  },  "success": true}
```

 

## API 2. Revoke access_token ​

```codeBlockLines_aHhF
curl --request POST 'https://www.binanceapis.com/oauth-api/v1/revoke-token' \--header 'Authorization: Bearer {access_token}'
```

 

Parameters:

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| access_token | String | YES |  |

Response:

```codeBlockLines_aHhF
{  "code": "000000",  "message": null,  "data": true, // true means clear access_token success  "success": true}
```

 

- API 1. Get user info
- API 2. Revoke access_token