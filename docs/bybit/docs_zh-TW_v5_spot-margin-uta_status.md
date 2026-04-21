[跳至主要内容](#)

本頁導覽

查詢統一帳戶下槓桿交易的開關狀態和槓桿倍數

> 覆蓋範圍: 全倉槓桿 (統一帳戶)

### HTTP 請求 ​

GET /v5/spot-margin-trade/state   Copy
### 請求參數 ​

無

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| spotLeverage | string | 槓桿倍數. 如果處於關閉狀態的話, 則返回 "" |
| spotMarginMode | string | 開關狀態. 1 : 開啟, 0 : 關閉 |
| effectiveLeverage | string | 實際借貸槓桿倍數。 精度保留2位小數，向下截取 |

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
GET /v5/spot-margin-trade/state HTTP/1.1Host: api.bybit.comX-BAPI-SIGN: XXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1692696840996X-BAPI-RECV-WINDOW: 5000
```

 

```codeBlockLines_e6Vv

```

 

```codeBlockLines_e6Vv
const { RestClientV5 } = require('bybit-api');const client = new RestClientV5({  testnet: true,  key: 'xxxxxxxxxxxxxxxxxx',  secret: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',});client  .getSpotMarginState()  .then((response) => {    console.log(response);  })  .catch((error) => {    console.error(error);  });
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "OK",    "result": {        "spotLeverage": "10",        "spotMarginMode": "1",        "effectiveLeverage": "1"    },    "retExtInfo": {},    "time": 1692696841231}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例