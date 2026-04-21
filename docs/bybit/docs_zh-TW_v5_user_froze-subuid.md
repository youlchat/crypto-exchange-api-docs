[跳至主要内容](#)

本頁導覽

凍結或解凍子帳戶。需使用 母 帳戶的API key。

提示

在調用接口時，使用的API key至少需要擁有以下其中一種權限

- 母API key: "Account Transfer（資產帳戶劃轉）", "Subaccount Transfer（母子帳戶劃轉）", "Withdrawal（提幣）"

### HTTP 請求 ​

POST /v5/user/frozen-sub-member   Copy
### 請求參數 ​

| 參數 | 是否必須 | 類型 | 說明 |
| --- | --- | --- | --- |
| subuid | true | integer | 子帳戶userId |
| frozen | true | integer | 0 ：解凍, 1 ：凍結 |

### 返回參數 ​

無

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
POST /v5/user/frozen-sub-member HTTP/1.1Host: api.bybit.comX-BAPI-SIGN: XXXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1676430842094X-BAPI-RECV-WINDOW: 5000Content-Type: application/json{    "subuid": 53888001,    "frozen": 1}
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(    testnet=True,    api_key="xxxxxxxxxxxxxxxxxx",    api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",)print(session.freeze_sub_uid(    subuid=53888001,    frozen=1,))
```

 

```codeBlockLines_e6Vv
const { RestClientV5 } = require('bybit-api');const client = new RestClientV5({  testnet: true,  key: 'xxxxxxxxxxxxxxxxxx',  secret: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',});client  .setSubUIDFrozenState(53888001, 1)  .then((response) => {    console.log(response);  })  .catch((error) => {    console.error(error);  });
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "",    "result": {},    "retExtInfo": {},    "time": 1676430697553}
```

 

- HTTP 請求
- 請求參數
- 返回參數
- 請求示例
- 響應示例