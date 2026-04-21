[跳至主要内容](#)

本頁導覽

信息

- 一旦mmp被觸發, 您的帳戶可以調用該接口進行主動解凍, 解凍後, qtyLimit 和 deltaLimit 就重置為0.
- 若帳戶沒有被凍結, 該重置接口能夠清除之前的交易, 即不計算重置前發生的總數量和淨交易delta, qtyLimit 和 deltaLimit 就重置為0.

### HTTP 請求 ​

POST /v5/account/mmp-reset   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| baseCoin | true | string | 交易幣種 |

### 響應參數 ​

無

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
POST /v5/account/mmp-reset HTTP/1.1Host: api.bybit.comX-BAPI-SIGN: XXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1675842997277X-BAPI-RECV-WINDOW: 5000Content-Type: application/json{    "baseCoin": "ETH"}
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(    testnet=True,    api_key="xxxxxxxxxxxxxxxxxx",    api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",)print(session.reset_mmp(    baseCoin="ETH",))
```

 

```codeBlockLines_e6Vv
const { RestClientV5 } = require('bybit-api');const client = new RestClientV5({    testnet: true,    key: 'xxxxxxxxxxxxxxxxxx',    secret: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',});client    .resetMMP('ETH')    .then((response) => {        console.log(response);    })    .catch((error) => {        console.error(error);    });
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "success"}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例