[跳至主要内容](#)

本頁導覽

信息

1. - 該接口是異步的, 請通過查詢請求確認最終兌換結果
2. - 確保您在報價單過期前確認該報價, 否則失效

### HTTP 請求 ​

POST /v5/asset/exchange/convert-execute   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| quoteTxId | true | string | 報價單ID, 來自於 提交報價的響應 |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| quoteTxId | string | 報價單ID |
| exchangeStatus | string | 兌換狀態 init processing success failure |

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
POST /v5/asset/exchange/convert-execute HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1720071899789X-BAPI-RECV-WINDOW: 5000Content-Type: application/jsonContent-Length: 52{    "quoteTxId": "10100108106409343501030232064"}
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(    testnet=True,    api_key="xxxxxxxxxxxxxxxxxx",    api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",)print(session.confirm_a_quote(    quoteTxId="10100108106409343501030232064",))
```

 

```codeBlockLines_e6Vv
const { RestClientV5 } = require('bybit-api');const client = new RestClientV5({  testnet: true,  key: 'xxxxxxxxxxxxxxxxxx',  secret: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',});client  .confirmConvertQuote({    quoteTxId: '10100108106409343501030232064',  })  .then((response) => {    console.log(response);  })  .catch((error) => {    console.error(error);  });
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "ok",    "result": {        "exchangeStatus": "processing",        "quoteTxId": "10100108106409343501030232064"    },    "retExtInfo": {},    "time": 1720071900529}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例