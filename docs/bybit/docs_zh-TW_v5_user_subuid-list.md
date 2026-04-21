[跳至主要内容](#)

本頁導覽

最多返回1000個子帳戶, 適合子帳戶較少的母帳戶調用, 需使用 母 帳戶的API key。如您有較多的子帳戶, 請使用 查詢子帳戶UID列表 (無限制) 接口。

提示

在調用接口時，使用的API key至少需要擁有以下其中一種權限

- 母API key: "Account Transfer（資產帳戶劃轉）", "Subaccount Transfer（母子帳戶劃轉）", "Withdrawal（提幣）"

### HTTP 請求 ​

GET /v5/user/query-sub-members   Copy
### 請求參數 ​

無

### 返回參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| subMembers | array | Object |
| > uid | string | 子帳戶userId |
| > username | string | 用戶名 |
| > memberType | integer | 1 : 普通子帳戶, 6 : 託管子帳戶 |
| > status | integer | 帳戶狀態. 1 : 正常 2 : 登陸封禁 4 : 凍結 |
| > accountMode | integer | 帳戶模式. 1 : 經典帳戶 3 : UTA帳戶 4 : UTA1.0 Pro 帳戶 5 : UTA2.0 帳戶 6 : UTA2.0 Pro 帳戶 |
| > remark | string | 備註 |

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
GET /v5/user/query-sub-members HTTP/1.1Host: api.bybit.comX-BAPI-SIGN: XXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1676430318405X-BAPI-RECV-WINDOW: 5000
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(    testnet=True,    api_key="xxxxxxxxxxxxxxxxxx",    api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",)print(session.get_sub_uid())
```

 

```codeBlockLines_e6Vv
const { RestClientV5 } = require('bybit-api');const client = new RestClientV5({  testnet: true,  key: 'xxxxxxxxxxxxxxxxxx',  secret: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',});client  .getSubUIDList()  .then((response) => {    console.log(response);  })  .catch((error) => {    console.error(error);  });
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "",    "result": {        "subMembers": [            {                "uid": "106314365",                "username": "xxxx02",                "memberType": 1,                "status": 1,                "remark": "",                "accountMode": 5            },            {                "uid": "106279879",                "username": "xxxx01",                "memberType": 1,                "status": 1,                "remark": "",                "accountMode": 6            }        ]    },    "retExtInfo": {},    "time": 1760388036728}
```

 

- HTTP 請求
- 請求參數
- 返回參數
- 請求示例
- 響應示例