[跳至主要内容](#)

本頁導覽

創建單帳號下 帳戶類型 間的劃轉操作

提示

- 每個帳戶類型有其可接受的幣種限制, 詳情請參考 可劃轉幣種 接口.

### HTTP 請求 ​

POST /v5/asset/transfer/inter-transfer   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| transferId | true | string | UUID. 請自行手動生成UUID |
| coin | true | string | 幣種 |
| amount | true | string | 劃入數量 |
| fromAccountType | true | string | 轉出賬戶類型 |
| toAccountType | true | string | 轉入賬戶類型 |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| transferId | string | UUID |
| status | string | 劃轉狀態 STATUS_UNKNOWN SUCCESS PENDING FAILED |

[運行實例 >>](/docs/zh-TW/api-explorer/v5/asset/create-inter-transfer)
---

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
POST v5/asset/transfer/inter-transfer HTTP/1.1Host: api-testnet.bybit.comX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1670986690556X-BAPI-RECV-WINDOW: 50000X-BAPI-SIGN: XXXXXContent-Type: application/json{    "transferId": "42c0cfb0-6bca-c242-bc76-4e6df6cbcb16",    "coin": "BTC",    "amount": "0.05",    "fromAccountType": "UNIFIED",    "toAccountType": "CONTRACT"}
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(    testnet=True,    api_key="xxxxxxxxxxxxxxxxxx",    api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",)print(session.create_internal_transfer(    transferId="42c0cfb0-6bca-c242-bc76-4e6df6cbcb16",    coin="BTC",    amount="0.05",    fromAccountType="UNIFIED",    toAccountType="CONTRACT",))
```

 

```codeBlockLines_e6Vv
const { RestClientV5 } = require('bybit-api');const client = new RestClientV5({  testnet: true,  key: 'xxxxxxxxxxxxxxxxxx',  secret: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',});client  .createInternalTransfer(    '42c0cfb0-6bca-c242-bc76-4e6df6cbcb16',    'BTC',    '0.05',    'UNIFIED',    'CONTRACT',  )  .then((response) => {    console.log(response);  })  .catch((error) => {    console.error(error);  });
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "success",    "result": {        "transferId": "42c0cfb0-6bca-c242-bc76-4e6df6cbab16",        "status": "SUCCESS"    },    "retExtInfo": {},    "time": 1670986962783}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例