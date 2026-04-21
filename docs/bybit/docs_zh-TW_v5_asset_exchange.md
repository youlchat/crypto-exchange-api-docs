[跳至主要内容](#)

本頁導覽

警告

您可能會遭遇較長的數據返回延遲

### HTTP 請求 ​

GET /v5/asset/exchange/order-record   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| fromCoin | false | string | 兌出幣種. e.g, BTC |
| toCoin | false | string | 兌入幣種. e.g, USDT |
| limit | false | integer | 每頁數量限制. [ 1 , 50 ] . 默認: 10 |
| cursor | false | string | 游標，用於翻頁 |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| nextPageCursor | string | 游標，用於翻頁 |
| orderBody | array | Object |
| > fromCoin | string | 兌出幣種 |
| > fromAmount | string | 兌出金額 |
| > toCoin | string | 兌入幣種 |
| > toAmount | string | 兌入金額 |
| > exchangeRate | string | 兌換匯率 |
| > createdTime | string | 兌換創建時間戳 (秒) |
| > exchangeTxId | string | 兌換訂單號 |

[運行實例 >>](/docs/zh-TW/api-explorer/v5/asset/exchange)
---

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
GET /v5/asset/exchange/order-record?limit=10 HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1672990462492X-BAPI-RECV-WINDOW: 5000
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(    testnet=True,    api_key="xxxxxxxxxxxxxxxxxx",    api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",)print(session.get_coin_exchange_records(    limit=10,))
```

 

```codeBlockLines_e6Vv
const { RestClientV5 } = require('bybit-api');const client = new RestClientV5({  testnet: true,  key: 'xxxxxxxxxxxxxxxxxx',  secret: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',});client  .getCoinExchangeRecords({ limit: 10 })  .then((response) => {    console.log(response);  })  .catch((error) => {    console.error(error);  });
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "OK",    "result": {        "orderBody": [            {                "fromCoin": "BTC",                "fromAmount": "0.100000000000000000",                "toCoin": "ETH",                "toAmount": "1.385866230000000000",                "exchangeRate": "13.858662380000000000",                "createdTime": "1672197760",                "exchangeTxId": "145102533285208544812654440448"            }        ],        "nextPageCursor": "173341:1672197760"    },    "retExtInfo": {},    "time": 1672990464021}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例