[跳至主要内容](#)

本頁導覽

您可以開關現貨對從功能, 僅限統一帳戶組合保證金模式下

### HTTP 請求 ​

POST /v5/account/set-hedging-mode   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| setHedgingMode | true | string | ON , OFF |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| retCode | integer | Result code |
| retMsg | string | Result message |

[運行實例 >>](/docs/zh-TW/api-explorer/v5/account/set-spot-hedge)
---

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
POST /v5/account/set-hedging-mode HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1700117968580X-BAPI-RECV-WINDOW: 5000Content-Type: application/jsonContent-Length: 31{    "setHedgingMode": "OFF"}
```

 

```codeBlockLines_e6Vv

```

 

```codeBlockLines_e6Vv
const { RestClientV5 } = require('bybit-api');const client = new RestClientV5({  testnet: true,  key: 'xxxxxxxxxxxxxxxxxx',  secret: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',});client  .setSpotHedging({    setHedgingMode: 'ON' | 'OFF',  })  .then((response) => {    console.log(response);  })  .catch((error) => {    console.error(error);  });
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "SUCCESS"}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例