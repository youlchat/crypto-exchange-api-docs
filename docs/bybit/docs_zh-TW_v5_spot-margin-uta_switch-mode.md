[跳至主要内容](#)

本頁導覽

全倉槓桿開關

> 覆蓋範圍: 全倉槓桿 (統一帳戶)

警告

您的帳戶需要先開啟全倉槓桿

### HTTP 請求 ​

POST /v5/spot-margin-trade/switch-mode   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| spotMarginMode | true | string | 1 : 開啟， 0 : 關閉 |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| spotMarginMode | string | 全倉槓桿狀態（ 1 : 開啟， 0 : 關閉） |

[運行實例 >>](/docs/zh-TW/api-explorer/v5/spot-margin-uta/switch-mode)
---

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
POST /v5/spot-margin-trade/switch-mode HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1672297794480X-BAPI-RECV-WINDOW: 5000Content-Type: application/json{    "spotMarginMode": "0"}
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(    testnet=True,    api_key="xxxxxxxxxxxxxxxxxx",    api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",)print(session.spot_margin_trade_toggle_margin_trade(    spotMarginMode="0",))
```

 

```codeBlockLines_e6Vv
const { RestClientV5 } = require('bybit-api');const client = new RestClientV5({  testnet: true,  key: 'xxxxxxxxxxxxxxxxxx',  secret: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',});client  .toggleSpotMarginTrade('0')  .then((response) => {    console.log(response);  })  .catch((error) => {    console.error(error);  });
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "OK",    "result": {        "spotMarginMode": "0"    },    "retExtInfo": {},    "time": 1672297795542}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例