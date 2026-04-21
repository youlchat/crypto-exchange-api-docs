[Skip to main content](#__docusaurus_skipToContent_fallback)

# Modify Virtual Subaccount

Frequency limit: 5 times/1s (User ID)

### Description ​

Modify the virtual sub-account. (It's required API key binding IP address)

### HTTP Request ​

- POST /api/v2/user/modify-virtual-subaccount

Request Example

```codeBlockLines_M058
curl -X POST "https://api.bitget.com/api/v2/user/modify-virtual-subaccount" \   -H "ACCESS-KEY:*******" \   -H "ACCESS-SIGN:*" \   -H "ACCESS-PASSPHRASE:*" \   -H "ACCESS-TIMESTAMP:1659076670000" \   -H "locale:en-US" \   -H "Content-Type: application/json" \     -d '{"subAccountUid": "1","permList":["spot_trade","contract_trade"], "status":"normal"}'
```

 

### Request Parameters ​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| subAccountUid | String | Yes | Sub-account Uid |
| permList | List < String > | Yes | Permissions  spot_trade Spot trade  contract_trade Futures trade read-write  read Read permissions |
| status | String | Yes | Sub-account status  normal Normal  freeze Freeze |

Response Example

```codeBlockLines_M058
{    "code": "00000",    "msg": "success",    "requestTime": 1682660666458,    "data": {        "result": "success"    }}
```

 

### Response Parameters ​

| Parameter | Type | Description |
| --- | --- | --- |
| result | String | Edit result  success Success  failure Failure |

### How was your Reading Experience with us?

★

★

★

★

★

Feedback