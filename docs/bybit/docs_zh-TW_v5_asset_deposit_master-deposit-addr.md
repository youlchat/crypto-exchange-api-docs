[跳至主要内容](#)

本頁導覽

警告

僅支持母帳號API key

### HTTP 請求 ​

GET /v5/asset/deposit/query-address   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| coin | true | string | 幣種 |
| chainType | false | string | 請使用 查詢幣種信息 響應字段 >> chain 作為這個字段的輸入 |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| coin | string | 幣種 |
| chains | array | Object |
| > chainType | string | 鏈類型 |
| > addressDeposit | string | 充值地址 |
| > tagDeposit | string | 地址的tag |
| > chain | string | 鏈名 |
| > batchReleaseLimit | string | 當前幣鏈每日充值限額. "-1" 表示無限制 |
| > contractAddress | string | 合約地址, 僅展示後6位. 如果沒有合約地址, 則為空字符串 "" |

[運行實例 >>](/docs/zh-TW/api-explorer/v5/asset/master-deposit-addr)
---

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
GET /v5/asset/deposit/query-address?coin=USDT&chainType=ETH HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1672192792371X-BAPI-RECV-WINDOW: 5000
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(    testnet=True,    api_key="xxxxxxxxxxxxxxxxxx",    api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",)print(session.get_master_deposit_address(    coin="USDT",    chainType="ETH",))
```

 

```codeBlockLines_e6Vv
const { RestClientV5 } = require('bybit-api');const client = new RestClientV5({  testnet: true,  key: 'xxxxxxxxxxxxxxxxxx',  secret: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',});client  .getMasterDepositAddress('USDT', 'ETH')  .then((response) => {    console.log(response);  })  .catch((error) => {    console.error(error);  });
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "success",    "result": {        "coin": "USDT",        "chains": [            {                "chainType": "Ethereum (ERC20)",                "addressDeposit": "XXXXXX",                "tagDeposit": "",                "chain": "ETH",                "batchReleaseLimit": "-1",                "contractAddress": "831ec7"            }        ]    },    "retExtInfo": {},    "time": 1736394811459}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例