[跳至主要内容](#)

本頁導覽

### HTTP 請求 ​

GET /v5/account/mmp-state   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| baseCoin | true | string | Base coin |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| result | array | Object |
| > baseCoin | string | 交易幣種 |
| > mmpEnabled | boolean | 帳戶是否開啟了mmp |
| > window | string | 時間窗口 (毫秒) |
| > frozenPeriod | string | 凍結時間長度 (毫秒) |
| > qtyLimit | string | 成交數量上限 |
| > deltaLimit | string | Delta值上限 |
| > mmpFrozenUntil | string | 解凍時間戳 (毫秒) |
| > mmpFrozen | boolean | 當前是否觸發了mmp凍結. true : mmpFrozenUntil的值有意義 false : 請忽略mmpFrozenUntil字段的值 |

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
POST /v5/account/mmp-reset HTTP/1.1Host: api.bybit.comX-BAPI-SIGN: XXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1675842997277X-BAPI-RECV-WINDOW: 5000Content-Type: application/json{    "baseCoin": "ETH"}
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(    testnet=True,    api_key="xxxxxxxxxxxxxxxxxx",    api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",)print(session.get_mmp_state(    baseCoin="ETH",))
```

 

```codeBlockLines_e6Vv
const { RestClientV5 } = require('bybit-api');const client = new RestClientV5({    testnet: true,    key: 'xxxxxxxxxxxxxxxxxx',    secret: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',});client    .getMMPState('ETH')    .then((response) => {        console.log(response);    })    .catch((error) => {        console.error(error);    });
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "OK",    "result": {        "result": [            {                "baseCoin": "BTC",                "mmpEnabled": true,                "window": "5000",                "frozenPeriod": "100000",                "qtyLimit": "0.01",                "deltaLimit": "0.01",                "mmpFrozenUntil": "1675760625519",                "mmpFrozen": false            }        ]    },    "retExtInfo": {},    "time": 1675843188984}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例