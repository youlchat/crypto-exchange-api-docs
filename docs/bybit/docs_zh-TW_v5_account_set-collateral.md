[跳至主要内容](#)

本頁導覽

用戶可以自行決定是否開啟統一帳戶中幣種是否進行抵押，默認都是 關閉 的

### HTTP 請求 ​

POST /v5/account/set-collateral-switch   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| coin | true | string | 幣種名稱 您可以從 這裡 獲取抵押品幣種 USDT, USDC不支持設置 |
| collateralSwitch | true | string | ON : 開啟抵押, OFF : 關閉抵押 |

### 響應參數 ​

無

[運行實例 >>](/docs/zh-TW/api-explorer/v5/account/set-collateral)
---

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
POST /v5/account/set-collateral-switch HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1690513916181X-BAPI-RECV-WINDOW: 5000Content-Type: application/jsonContent-Length: 55{    "coin": "BTC",    "collateralSwitch": "ON"}
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(    testnet=True,    api_key="xxxxxxxxxxxxxxxxxx",    api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",)print(session.set_collateral_coin(    coin="BTC",    collateralSwitch="ON"))
```

 

```codeBlockLines_e6Vv
const { RestClientV5 } = require('bybit-api');const client = new RestClientV5({  testnet: true,  key: 'xxxxxxxxxxxxxxxxxx',  secret: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',});client  .setCollateralCoin({    coin: 'BTC',    collateralSwitch: 'ON',  })  .then((response) => {    console.log(response);  })  .catch((error) => {    console.error(error);  });
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "SUCCESS",    "result": {},    "retExtInfo": {},    "time": 1690515818656}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例