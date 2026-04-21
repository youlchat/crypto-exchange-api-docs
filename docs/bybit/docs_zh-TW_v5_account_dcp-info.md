[跳至主要内容](#)

本頁導覽

查詢帳戶的期貨 / 現貨 / 期權的dcp配置. 在調用接口前, 請確保已經和客戶經理申請了帳戶DCP開通

- 只有配置了的母子帳戶能夠從該接口查詢到信息, 沒有配置的母帳戶或者子帳戶調用該接口總是返回空
- 在配置時, 若只申請部分業務線, 比如只申請開通期貨, 則現貨和期權是不會返回數據的

### HTTP 請求 ​

GET /v5/account/query-dcp-info   Copy
### 請求參數 ​

無

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| dcpInfos | array < object > |  |
| > product | string | SPOT , DERIVATIVES , OPTIONS |
| > dcpStatus | string | 設置斷線保護時間 開關狀態: ON |
| > timeWindow | string | 設置的DCP觸發時間窗口. 範圍為 [3, 300] 秒, 默認: 10 秒 |

### 請求示例 ​

- HTTP
- Node.js

```codeBlockLines_e6Vv
GET /v5/account/query-dcp-info HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1717065530867X-BAPI-RECV-WINDOW: 5000
```

 

```codeBlockLines_e6Vv
const { RestClientV5 } = require('bybit-api');const client = new RestClientV5({  testnet: true,  key: 'xxxxxxxxxxxxxxxxxx',  secret: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',});client  .getDCPInfo()  .then((response) => {    console.log(response);  })  .catch((error) => {    console.error(error);  });
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
// 下面這個實例意味著帳戶只配置了現貨和期貨的dcp功能{    "retCode": 0,    "retMsg": "success",    "result": {        "dcpInfos": [            {                "product": "SPOT",                "dcpStatus": "ON",                "timeWindow": "10"            },            {                "product": "DERIVATIVES",                "dcpStatus": "ON",                "timeWindow": "10"            }        ]    },    "retExtInfo": {},    "time": 1717065531697}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例