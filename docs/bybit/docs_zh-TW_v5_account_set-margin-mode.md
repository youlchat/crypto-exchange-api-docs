[跳至主要内容](#)

本頁導覽

用戶如果不設置，默認按全倉保證金

### HTTP 請求 ​

POST /v5/account/set-margin-mode   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| setMarginMode | true | string | ISOLATED_MARGIN (逐倉保證金模式)  REGULAR_MARGIN （全倉保證金模式）  PORTFOLIO_MARGIN （組合保證金模式） |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| reasons | array | Object. 若請求提交成功, 則返回空數組 |
| > reasonCode | string | 失敗錯誤碼 |
| > reasonMsg | string | 失敗錯誤消息 |

[運行實例 >>](/docs/zh-TW/api-explorer/v5/account/set-margin-mode)
---

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
POST /v5/account/set-margin-mode HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1672134396332X-BAPI-RECV-WINDOW: 5000Content-Type: application/json{    "setMarginMode": "PORTFOLIO_MARGIN"}
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(    testnet=True,    api_key="xxxxxxxxxxxxxxxxxx",    api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",)print(session.set_margin_mode(    setMarginMode="PORTFOLIO_MARGIN",))
```

 

```codeBlockLines_e6Vv
const { RestClientV5 } = require('bybit-api');const client = new RestClientV5({    testnet: true,    key: 'xxxxxxxxxxxxxxxxxx',    secret: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',});client    .setMarginMode('PORTFOLIO_MARGIN')    .then((response) => {        console.log(response);    })    .catch((error) => {        console.error(error);    });
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 3400045,    "retMsg": "Set margin mode failed",    "result": {        "reasons": [            {                "reasonCode": "3400000",                "reasonMsg": "Equity needs to be equal to or greater than 1000 USDC"            }        ]    }}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例