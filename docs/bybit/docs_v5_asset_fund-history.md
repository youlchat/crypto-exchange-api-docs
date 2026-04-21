[Skip to main content](#)

On this page

Return transaction log in Funding Account. This endpoint supports filtering by transaction type and time range.

### HTTP Request ​

GET /v5/asset/fundinghistory   Copy
### Request Parameters ​

| Parameter | Required | Type | Comments |
| --- | --- | --- | --- |
| createTimeFrom | false | string | Start timestamp (seconds). Must be used together with createTimeTo . The interval between createTimeFrom and createTimeTo cannot exceed 7 days. If neither is provided, defaults to the last 7 days |
| createTimeTo | false | string | End timestamp (seconds). Must be used together with createTimeFrom . The interval between createTimeFrom and createTimeTo cannot exceed 7 days. If neither is provided, defaults to the last 7 days |
| limit | false | string | Limit for data size per page. [ 1 , 100 ] . Default: 10 |
| cursor | false | string | Cursor, used for pagination |

### Response Parameters ​

| Parameter | Type | Comments |
| --- | --- | --- |
| nextPageCursor | string | Cursor for next page |
| list | array | Transaction list |
| > memberId | string | Member ID |
| > currency | string | Coin symbol |
| > ioDirection | string | Direction. I : In, O : Out |
| > txnAmt | string | Transaction amount |
| > afterAmt | string | Balance after transaction |
| > createTime | string | Create time (Unix seconds) |
| > showBusiType | string | Business type (localized key) |
| > showBusiTypeEn | string | Business type in English |
| > description | string | Description (localized key) |
| > descriptionEn | string | Description in English |

---

### Request Example ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
GET /v5/asset/fundinghistory?limit=1&cursor=MTM3MTU3OTk= HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1739433600000X-BAPI-RECV-WINDOW: 5000
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(    testnet=True,    api_key="xxxxxxxxxxxxxxxxxx",    api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",)print(session.get_asset_overview(    limit=1))
```

 

```codeBlockLines_e6Vv

```

 

### Response Example ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "OK",    "result": {        "nextPageCursor": "MTM3MTU3OTk=",        "list": [            {                "memberId": "290118",                "currency": "BTC",                "ioDirection": "I",                "txnAmt": "0.00003561",                "afterAmt": "7.5547230662687035",                "createTime": "1772669763",                "showBusiType": "fundingAccountRecordEarn",                "showBusiTypeEn": "Earn",                "description": "fundingAccountRecordFlexSavingInterestDistribution",                "descriptionEn": "Easy Earn | Flexible Interest Distribution"            }        ]    },    "retExtInfo": {},    "time": 1772699449372}
```

 

- HTTP Request
- Request Parameters
- Response Parameters
- Request Example
- Response Example