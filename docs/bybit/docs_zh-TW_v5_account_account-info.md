[跳至主要内容](#)

本頁導覽

該接口可以查詢統一帳戶的保證金模式, 當前帳戶模式等配置

### HTTP 請求 ​

GET /v5/account/info   Copy
### 請求參數 ​

無

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| unifiedMarginStatus | integer | 帳戶狀態類型 |
| marginMode | string | ISOLATED_MARGIN (逐倉保證金)  REGULAR_MARGIN （全倉保證金）  PORTFOLIO_MARGIN （組合保證金） |
| isMasterTrader | boolean | 是否為帶單帳戶. true , false |
| spotHedgingStatus | string | 是否開啟現貨對衝. ON , OFF |
| updatedTime | string | 賬戶數據更新的時間，毫秒時間戳 |
| dcpStatus | string | 廢棄 字段, 總是 OFF . 請使用 查詢DCP配置 |
| timeWindow | integer | 廢棄 字段, 總是 0 . 請使用 查詢DCP配置 |
| smpGroup | integer | 廢棄 字段, 總是 0 . 請調用 查詢SMP組ID |

[運行實例 >>](/docs/zh-TW/api-explorer/v5/account/account-info)
---

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
GET /v5/account/info HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1672129307221X-BAPI-RECV-WINDOW: 5000
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(    testnet=True,    api_key="xxxxxxxxxxxxxxxxxx",    api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",)print(session.get_account_info())
```

 

```codeBlockLines_e6Vv
const { RestClientV5 } = require('bybit-api');const client = new RestClientV5({    testnet: true,    key: 'xxxxxxxxxxxxxxxxxx',    secret: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',});client    .getAccountInfo()    .then((response) => {        console.log(response);    })    .catch((error) => {        console.error(error);    });
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "OK",    "result": {        "marginMode": "REGULAR_MARGIN",        "updatedTime": "1697078946000",        "unifiedMarginStatus": 4,        "dcpStatus": "OFF",        "timeWindow": 10,        "smpGroup": 0,        "isMasterTrader": false,        "spotHedgingStatus": "OFF"    }}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例