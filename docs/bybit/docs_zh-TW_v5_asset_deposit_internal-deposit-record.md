[跳至主要内容](#)

本頁導覽

查詢Bybit平台內部充值紀錄

規則

- 開始時間和截止時間差最大限制為30天
- 支持使用母、子帳戶的api key查詢各自的入金紀錄

### HTTP 請求 ​

GET /v5/asset/deposit/query-internal-record   Copy
### 請求參數 ​

| 參數 | 是否必須 | 類型 | 說明 |
| --- | --- | --- | --- |
| txID | false | string | 內部轉帳交易ID |
| startTime | false | integer | 開始時間 (精確到毫秒)。 默認為當前時間之前30天 |
| endTime | false | integer | 結束時間 (精確到毫秒)。 默認為當前時間 |
| coin | false | string | 幣種名：舉例，BTC。默認全部 |
| cursor | false | string | 游標信息：用來分頁。 默認空 |
| limit | false | integer | 每頁條數, [ 1 , 50 ] 默認為50 |

### 返回參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| rows | array | Object |
| > id | string | ID |
| > type | integer | 1 : 內部充值 |
| > coin | string | 充值的幣種 |
| > amount | string | 充值的數量 |
| > txID | string | 交易ID。充值失敗/取消充值：為空 |
| > status | integer | 1=處理中 2=已完成 3=充值失敗 |
| > address | string | 郵箱地址或者手機號 |
| > fromMemberId | string | 來源UID |
| > createdTime | string | 充值創建時間戳 |
| txID | string | 內部轉帳交易ID |
| > taxDepositRecordsId | string | Bybit EU（奧地利）用戶用於稅務目的, 保稅記錄id |
| > taxStatus | integer | Bybit EU（奧地利）用戶用於稅務目的 0: No reporting required 1: Reporting pending 2: Reporting completed |
| nextPageCursor | string | 游標信息：用來分頁 |

[運行實例 >>](/docs/zh-TW/api-explorer/v5/asset/internal-deposit-record)
---

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
GET /v5/asset/deposit/query-internal-record HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1682099024473X-BAPI-RECV-WINDOW: 50000
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(    testnet=True,    api_key="xxxxxxxxxxxxxxxxxx",    api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",)print(session.get_internal_deposit_records(    startTime=1667260800000,    endTime=1667347200000,))
```

 

```codeBlockLines_e6Vv
const { RestClientV5 } = require('bybit-api');const client = new RestClientV5({  testnet: true,  key: 'xxxxxxxxxxxxxxxxxx',  secret: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',});client  .getInternalDepositRecords({    startTime: 1667260800000,    endTime: 1667347200000,  })  .then((response) => {    console.log(response);  })  .catch((error) => {    console.error(error);  });
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "success",    "result": {        "rows": [            {                "id": "1103",                "amount": "0.1",                "type": 1,                "coin": "ETH",                "address": "xxxx***@gmail.com",                "status": 2,                "createdTime": "1705393280",                "txID": "77c37e5c-d9fa-41e5-bd13-c9b59d95"，                "taxDepositRecordsId": "0",                "taxStatus": 0,            }        ],        "nextPageCursor": "eyJtaW5JRCI6MTEwMywibWF4SUQiOjExMDN9"    },    "retExtInfo": {},    "time": 1705395632689}
```

 

- HTTP 請求
- 請求參數
- 返回參數
- 請求示例
- 響應示例