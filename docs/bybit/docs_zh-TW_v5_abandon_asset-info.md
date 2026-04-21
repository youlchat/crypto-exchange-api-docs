[跳至主要内容](#)

本頁導覽

該接口廢棄

### HTTP 請求 ​

GET /v5/asset/transfer/query-asset-info   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| accountType | true | string | 賬戶類型, SPOT |
| coin | false | string | 幣種 |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| spot | Object |  |
| > status | string | 賬戶狀態. ACCOUNT_STATUS_NORMAL : 正常, ACCOUNT_STATUS_UNSPECIFIED : 禁用 |
| > assets | array | Object |
| >> coin | string | 幣種 |
| >> frozen | string | 掛單凍結金額 |
| >> free | string | 可用余額 |
| >> withdraw | string | 提現中金額 |

[運行實例 >>](/docs/zh-TW/api-explorer/v5/asset/asset-info)
---

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
GET /v5/asset/transfer/query-asset-info?accountType=SPOT&coin=ETH HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1672136538042X-BAPI-RECV-WINDOW: 5000
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(    testnet=True,    api_key="xxxxxxxxxxxxxxxxxx",    api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",)print(session.get_spot_asset_info(    accountType="FUND",    coin="USDC",))
```

 

```codeBlockLines_e6Vv
const { RestClientV5 } = require('bybit-api');const client = new RestClientV5({  testnet: true,  key: 'xxxxxxxxxxxxxxxxxx',  secret: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',});client  .getAssetInfo({ accountType: 'FUND', coin: 'USDC' })  .then((response) => {    console.log(response);  })  .catch((error) => {    console.error(error);  });
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "success",    "result": {        "spot": {            "status": "ACCOUNT_STATUS_NORMAL",            "assets": [                {                    "coin": "ETH",                    "frozen": "0",                    "free": "11.53485",                    "withdraw": ""                }            ]        }},    "retExtInfo": {},    "time": 1672136539127}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例