[跳至主要内容](#)

本頁導覽

查詢交易手續費率

### HTTP 請求 ​

GET /v5/account/fee-rate   Copy
| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| category | true | string | 產品類型. spot , linear , inverse , option |
| symbol | false | string | 合約名稱. 僅 spot , linear , inverse 有效 |
| baseCoin | false | string | 交易幣種. SOL , BTC , ETH .僅 option 有效 |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| category | string | 產品類型. spot , option . 期貨不返回該字段 |
| list | array | Object |
| > symbol | string | 合約名稱. 期權總是為 "" |
| > baseCoin | string | 交易幣種. SOL , BTC , ETH 現貨和期貨不返回該字段 |
| > takerFeeRate | string | 吃單手續費率 |
| > makerFeeRate | string | 掛單手續費率 |

[運行實例 >>](/docs/zh-TW/api-explorer/v5/account/fee-rate)
---

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
GET /v5/account/fee-rate?symbol=ETHUSDT HTTP/1.1Host: api.bybit.comX-BAPI-SIGN: XXXXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1676360412362X-BAPI-RECV-WINDOW: 5000
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(    testnet=True,    api_key="xxxxxxxxxxxxxxxxxx",    api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",)print(session.get_fee_rates(    symbol="ETHUSDT",))
```

 

```codeBlockLines_e6Vv
const { RestClientV5 } = require('bybit-api');const client = new RestClientV5({    testnet: true,    key: 'xxxxxxxxxxxxxxxxxx',    secret: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',});client    .getFeeRate({        category: 'linear',        symbol: 'ETHUSDT',    })    .then((response) => {        console.log(response);    })    .catch((error) => {        console.error(error);    });
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "OK",    "result": {        "list": [            {                "symbol": "ETHUSDT",                "takerFeeRate": "0.0006",                "makerFeeRate": "0.0001"            }        ]    },    "retExtInfo": {},    "time": 1676360412576}
```

 

- HTTP 請求
- 響應參數
- 請求示例
- 響應示例