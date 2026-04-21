[跳至主要内容](#)

本頁導覽

查詢某個母帳戶的子帳號列表, 返回至多2000個子帳戶, 如果您有更多, 可以調用這個 接口 .

信息

僅支持母帳號API key

### HTTP 請求 ​

GET /v5/asset/transfer/query-sub-member-list   Copy
### 請求參數 ​

無

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| subMemberIds | array < string > | 所有子帳號 |
| transferableSubMemberIds | array < string > | 已經開啟了萬能劃轉的子帳號 |

[運行實例 >>](/docs/zh-TW/api-explorer/v5/asset/sub-uid-list)
---

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
GET /v5/asset/transfer/query-sub-member-list HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1672147239931X-BAPI-RECV-WINDOW: 5000
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(    testnet=True,    api_key="xxxxxxxxxxxxxxxxxx",    api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",)print(session.get_sub_uid())
```

 

```codeBlockLines_e6Vv
const { RestClientV5 } = require('bybit-api');const client = new RestClientV5({  testnet: true,  key: 'xxxxxxxxxxxxxxxxxx',  secret: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',});client  .getSubUID()  .then((response) => {    console.log(response);  })  .catch((error) => {    console.error(error);  });
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "success",    "result": {        "subMemberIds": [            "554117",            "592324",            "592334",            "1055262",            "1072055",            "1119352"        ],        "transferableSubMemberIds": [            "554117",            "592324"        ]    },    "retExtInfo": {},    "time": 1672147241320}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例