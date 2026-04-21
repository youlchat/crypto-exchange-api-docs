[跳至主要内容](#)

本頁導覽

設置充值後的自動轉入帳戶類型。該功能與 網頁端 -設置-充值保持一致。

信息

- 資金會默認充值至資金帳戶, 通過該接口設置自動劃轉帳戶後，系統將會自動劃轉至目標帳戶。
- 僅支持 主帳號 調用。

### HTTP 請求 ​

POST /v5/asset/deposit/deposit-to-account   Copy
### 請求參數 ​

| 參數 | 是否必須 | 類型 | 說明 |
| --- | --- | --- | --- |
| accountType | true | string | 帳戶類型 UNIFIED（統一帳戶） FUND（資金帳戶） EARN（理財帳戶） |

### 返回參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| status | integer | 請求狀態: 1 : 修改成功 0 : 修改失敗 |

[運行實例 >>](/docs/zh-TW/api-explorer/v5/asset/set-deposit-acct)
---

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
POST /v5/asset/deposit/deposit-to-account HTTP/1.1Host: api.bybit.comX-BAPI-SIGN: XXXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1676887913670X-BAPI-RECV-WINDOW: 50000Content-Type: application/json{    "accountType": "CONTRACT"}
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(    testnet=True,    api_key="xxxxxxxxxxxxxxxxxx",    api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",)print(session.set_deposit_account(    accountType="CONTRACT",))
```

 

```codeBlockLines_e6Vv
const { RestClientV5 } = require('bybit-api');const client = new RestClientV5({  testnet: true,  key: 'xxxxxxxxxxxxxxxxxx',  secret: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',});client  .setDepositAccount({    accountType: 'CONTRACT'  })  .then((response) => {    console.log(response);  })  .catch((error) => {    console.error(error);  });
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "success",    "result": {        "status": 1    },    "retExtInfo": {},    "time": 1676887914363}
```

 

- HTTP 請求
- 請求參數
- 返回參數
- 請求示例
- 響應示例