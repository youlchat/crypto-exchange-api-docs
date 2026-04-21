[Skip to main content](#__docusaurus_skipToContent_fallback)

# Create Virtual Subaccount Apikey

Frequency limit: 5 times/1s (User ID)

### Description ​

Only supports API Key calls from the main account, and the API Key needs to be bound to an IP address.

Create the virtual sub-account apikey

### HTTP Request ​

- POST /api/v2/user/create-virtual-subaccount-apikey

Request Example

```codeBlockLines_M058
curl -X POST "https://api.bitget.com/api/v2/user/create-virtual-subaccount-apikey" \   -H "ACCESS-KEY:*******" \   -H "ACCESS-SIGN:*" \   -H "ACCESS-PASSPHRASE:*" \   -H "ACCESS-TIMESTAMP:1659076670000" \   -H "locale:en-US" \   -H "Content-Type: application/json" \     -d '{    "subAccountUid":"1",    "passphrase":"pssword1",    "label":"test1_account",    "ipList":["127.0.0.1"],    "permList":[        "spot_trade"    ]}'
```

 

### Request Parameters ​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| subAccountUid | String | Yes | Sub-account uid |
| passphrase | String | Yes | Passcode English letters of 8 − 32 characters + numbers |
| label | String | Yes | Note Length 20 |
| ipList | List < String > | No | ip whitelist  Up to 30, if not then ip whitelist is set to empty. |
| permList | List < String > | Yes | Sub-account permissions  spot_trade : Spot trade  margin_trade : Spot Marign trade  contract_trade : Futures trade read-write  transfer :Wallet transfer  read : Read permissions |

Response Example

```codeBlockLines_M058
{  "code": "00000",  "msg": "success",  "requestTime": 1682660169412,  "data": {    "subAccountUid": "1",    "label": "test1_account",    "subAccountApiKey": "xx_xxx",    "secretKey": "xxx",    "permList": [      "spot_trade"    ],    "ipList": [      "127.0.0.1"    ]  }}
```

 

### Response Parameters ​

| Parameter | Type | Description |
| --- | --- | --- |
| subAccountUid | String | Sub-account uid |
| subAccountApiKey | String | Sub-account apikey |
| secretKey | String | Sub-account private key |
| permList | List < String > | Sub-account permissions  spot_trade : Spot trade  margin_trade : Spot Marign trade  contract_trade : Futures trade read-write  transfer :Wallet transfer  read : Read permissions |
| label | String | Sub-account apikey note |
| ipList | List < String > | ip whitelist |

### How was your Reading Experience with us?

★

★

★

★

★

Feedback