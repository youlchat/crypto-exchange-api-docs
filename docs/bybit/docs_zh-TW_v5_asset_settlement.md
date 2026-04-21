[跳至主要内容](#)

本頁導覽

查詢USDC合約的結算紀錄

信息

- 在極端市場波動期間, 此介面可能會出現延遲增加或資料傳遞暫時延遲的情況

### HTTP 請求 ​

GET /v5/asset/settlement-record   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| category | true | string | 產品類型. linear |
| symbol | false | string | 合約名稱 |
| startTime | false | integer | 開始時間戳 (毫秒) startTime 和 endTime都不傳入, 則默認返回最近30天的數據 startTime 和 endTime都傳入的話, 則確保endTime - startTime <= 30天 若只傳startTime，則查詢startTime和startTime+30天的數據 若只傳endTime，則查詢endTime-30天和endTime的數據 |
| endTime | false | integer | 結束時間 (毫秒) |
| limit | false | integer | 每頁數量限制. [ 1 , 50 ] . 默認: 20 |
| cursor | false | string | 游標，用於翻頁 |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| category | string | 產品類型 |
| list | array | Object |
| > symbol | string | 合約名稱 |
| > side | string | Buy , Sell |
| > size | string | 倉位大小 |
| > sessionAvgPrice | string | 結算價格 |
| > markPrice | string | 標記價格 |
| > realisedPnl | string | 已實現盈虧 |
| > createdTime | string | 結算時間 (毫秒) |
| nextPageCursor | string | 游標，用於翻頁 |

[運行實例 >>](/docs/zh-TW/api-explorer/v5/asset/settlement)
---

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
GET /v5/asset/settlement-record?category=linear HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1672284883483X-BAPI-RECV-WINDOW: 5000
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(    testnet=True,    api_key="xxxxxxxxxxxxxxxxxx",    api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",)print(session.get_usdc_contract_settlement(    category="linear",))
```

 

```codeBlockLines_e6Vv
const { RestClientV5 } = require('bybit-api');const client = new RestClientV5({  testnet: true,  key: 'xxxxxxxxxxxxxxxxxx',  secret: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',});client  .getSettlementRecords({ category: 'linear' })  .then((response) => {    console.log(response);  })  .catch((error) => {    console.error(error);  });
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "OK",    "result": {        "nextPageCursor": "116952%3A1%2C116952%3A1",        "category": "linear",        "list": [            {                "realisedPnl": "-71.28",                "symbol": "BTCPERP",                "side": "Buy",                "markPrice": "16620",                "size": "1.5",                "createdTime": "1672214400000",                "sessionAvgPrice": "16620"            }        ]    },    "retExtInfo": {},    "time": 1672284884285}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例