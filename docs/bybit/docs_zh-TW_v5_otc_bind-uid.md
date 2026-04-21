[跳至主要内容](#)

本頁導覽

對於場外借貸產品, 您可以自行綁定新的UID到風險單元內或者解綁某個UID

信息

- 風險單元的主UID不能解綁
- 綁定的UID必須升級到了UTA Pro

### HTTP 請求 ​

POST /v5/ins-loan/association-uid   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| uid | true | string | UID 綁定  a) 調用接口的key必須來自風險單元內的任意uid;  b) 目標帳戶不能有機構借貸 解綁  a) 調用接口的key必須來自風險單元內的任意uid;  b) 準備解綁的uid不能和調用接口的uid一樣 |
| operate | true | string | 0 : 綁定, 1 : 解綁 |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| uid | string | UID |
| operate | string | 0 : 綁定, 1 : 解綁 |

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
POST /v5/ins-loan/association-uid HTTP/1.1Host: api-testnet.bybit.comX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1699257853101X-BAPI-RECV-WINDOW: 5000X-BAPI-SIGN: XXXXXContent-Type: application/jsonContent-Length: 43{    "uid": "592324",    "operate": "0"}
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(    testnet=True,    api_key="xxxxxxxxxxxxxxxxxx",    api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",)print(session.bind_or_unbind_uid(uid="592324", operate="0"))
```

 

```codeBlockLines_e6Vv
const { RestClientV5 } = require('bybit-api');const client = new RestClientV5({  testnet: true,  key: 'xxxxxxxxxxxxxxxxxx',  secret: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',});client  .bindOrUnbindUID({    uid: 'yourUID',    operate: '0', // 0 for bind, 1 for unbind  })  .then((response) => {    console.log(response);  })  .catch((error) => {    console.error(error);  });
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "OK",    "result": {        "uid": "592324",        "operate": "0"    },    "retExtInfo": {},    "time": 1699257746135}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例