[Skip to main content](#__docusaurus_skipToContent_fallback)

# Get Subaccount Apikey List

Rate Limit: 5 req/sec/UID

### Description ​

Only supports API Key calls from the main account, and the API Key needs to be bound to an IP address

Support to get virtual sub-account or general sub-account API Key list

### HTTP Request ​

- GET /api/v2/user/virtual-subaccount-apikey-list

Request Example

```codeBlockLines_M058
curl -X GET "https://api.bitget.com/api/v2/user/virtual-subaccount-apikey-list?subAccountUid=1" \   -H "ACCESS-KEY:*******" \   -H "ACCESS-SIGN:*" \   -H "ACCESS-PASSPHRASE:*" \   -H "ACCESS-TIMESTAMP:1659076670000" \   -H "locale:en-US" \   -H "Content-Type: application/json" 
```

 

### Request Parameters ​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| subAccountUid | String | Yes | Sub-account uid |

Response Example

```codeBlockLines_M058
{    "code": "00000",    "msg": "success",    "requestTime": 1682661432874,    "data": [        {            "subAccountUid": "1",            "label": "1682396356594",            "subAccountApiKey": "xx_xxx",            "permList": [                "spot_trade",                "margin_trade",                "contract_trade"            ],            "ipList": [                "127.0.0.1"            ]        }    ]}
```

 

### Response Parameters ​

| Parameter | Type | Description |
| --- | --- | --- |
| subAccountUid | String | Sub-account uid |
| subAccountApiKey | String | Sub-account ApiKey |
| permList | List | Sub-account permissions  spot_trade : Spot trade  margin_trade : Spot Marign trade  contract_trade : Futures trade read-write  transfer :Wallet transfer  read : Read permissions |
| label | String | Sub-account apikey note |
| ipList | List | ip whitelist |

### How was your Reading Experience with us?

★

★

★

★

★

Feedback