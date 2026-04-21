[Skip to main content](#__docusaurus_skipToContent_fallback)

# Create Virtual Subaccount

Frequency limit: 5 times/1s (User ID)

### Description ​

This interface currently supports the creation of virtual sub-accounts in batch.(It's required API key binding IP address)

### HTTP Request ​

- POST /api/v2/user/create-virtual-subaccount

Request Example

```codeBlockLines_M058
curl -X POST "https://api.bitget.com/api/v2/user/create-virtual-subaccount" \   -H "ACCESS-KEY:*******" \   -H "ACCESS-SIGN:*" \   -H "ACCESS-PASSPHRASE:*" \   -H "ACCESS-TIMESTAMP:1659076670000" \   -H "locale:en-US" \   -H "Content-Type: application/json" \  -d '{"subAccountList": ["testtest"]}'
```

 

### Request Parameters ​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| subAccountList | List < String > | Yes | Virtual alias 8-character English letters,Global unique |

Response Example

```codeBlockLines_M058
{    "code": "00000",    "msg": "success",    "requestTime": 1682660169412,    "data": {        "failureList": [            {                "subaAccountName": "****@*****.com"            }        ],        "successList": [            {                "subaAccountUid": "**********",                "subaAccountName": "****@*****.com",                "status": "normal",                "label": "",                "permList": [                    "contract_trade",                    "spot_trade"                ],                "cTime": "1682660169573",                "uTime": "1682660169573"            }        ]    }}
```

 

### Response Parameters ​

| Parameter | Type | Description |
| --- | --- | --- |
| failureList | Array | Sub-account array creation failed  - Alias already exists  - The number of sub-accounts created has reached the limit |
| subaAccountName | String | Sub-account name |
| successList | Array | Sub-account array created successfully |
| subaAccountUid | String | Sub-account uid |
| subaAccountName | String | Sub-account name |
| status | String | Sub-account status  normal Normal  freeze Freeze  del Deleted |
| permList | List | Sub-account permissions  spot_trade Spot trade  contract_trade Futures trade read-write  read Read permissions |
| label | String | Note |
| cTime | String | Sub-account creation time, Unix millisecond timestamps. |
| uTime | String | Sub-account update time, Unix millisecond timestamps. |

### How was your Reading Experience with us?

★

★

★

★

★

Feedback