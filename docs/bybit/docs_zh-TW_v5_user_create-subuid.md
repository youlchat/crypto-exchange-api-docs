[跳至主要内容](#)

本頁導覽

創建新的子帳戶。需使用 母 帳戶的API key。

提示

在調用接口時，使用的API key至少需要擁有以下其中一種權限

- 母API key: "Account Transfer（資產帳戶劃轉）", "Subaccount Transfer（母子帳戶劃轉）", "Withdrawal（提幣）"

信息

第三方託管帳戶，例如copper, fireblock，不支持使用該接口創建子帳戶

### HTTP 請求 ​

POST /v5/user/create-sub-member   Copy
### 請求參數 ​

| 參數 | 是否必須 | 類型 | 說明 |
| --- | --- | --- | --- |
| username | true | string | 給新的子帳戶創建一個用戶名。 6-16位字符，須同時含有數字和字母。 不能與已存在或已刪除的帳戶用戶名重複。 |
| password | false | string | 給新的子帳戶設置一個密碼。 8-30位字符，須同時含有數字和大小寫字母。 |
| memberType | true | integer | 1 : 普通子帳戶, 6 : 託管子帳戶 |
| switch | false | integer | 0 : 關閉快捷登陸 (默認關閉) 1 : 打開快捷登陸. |
| isUta | false | boolean | 廢棄 , 總是創建UTA子帳戶 |
| note | false | string | 設置備註 |

### 返回參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| uid | string | 子帳戶userId |
| username | string | 給新的子帳戶創建一個用戶名 6-16位字符，須同時含有數字和字母。 不能與已存在或已刪除的帳戶用戶名重複。 |
| memberType | integer | 1 : 普通子帳戶, 6 : 託管子帳戶 |
| status | integer | 帳戶狀態 1 : 正常 2 : 登陸封禁 4 : 凍結 |
| remark | string | 設置的備註 |

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
POST /v5/user/create-sub-member HTTP/1.1Host: api.bybit.comX-BAPI-SIGN: XXXXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1676429344202X-BAPI-RECV-WINDOW: 5000Content-Type: application/json{    "username": "xxxxx",    "memberType": 1,    "switch": 1,    "note": "test"}
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(    testnet=True,    api_key="xxxxxxxxxxxxxxxxxx",    api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",)print(session.create_sub_uid(    username="xxxxx",    memberType=1,    switch=1,    note="test",))
```

 

```codeBlockLines_e6Vv
const { RestClientV5 } = require('bybit-api');const client = new RestClientV5({  testnet: true,  key: 'xxxxxxxxxxxxxxxxxx',  secret: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',});client  .createSubMember({    username: 'xxxxx',    memberType: 1,    switch: 1,    note: 'test',  })  .then((response) => {    console.log(response);  })  .catch((error) => {    console.error(error);  });
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "",    "result": {        "uid": "53888000",        "username": "xxxxx",        "memberType": 1,        "status": 1,        "remark": "test"    },    "retExtInfo": {},    "time": 1676429344734}
```

 

- HTTP 請求
- 請求參數
- 返回參數
- 請求示例
- 響應示例