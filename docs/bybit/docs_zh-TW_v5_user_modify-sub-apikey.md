[跳至主要内容](#)

本頁導覽

修改子帳戶API key的設置, 支持母帳戶管理子帳戶key的設置, 或者子帳戶key直接修改本身。

提示

在調用接口時，使用的API key至少需要擁有以下其中一種權限

- 子API key: "Account Transfer（資產帳戶劃轉）", "Subaccount Transfer（母子帳戶劃轉）"
- 母API key: "Account Transfer（資產帳戶劃轉）", "Subaccount Transfer（母子帳戶劃轉）", "Withdrawal（提幣）"

### HTTP 請求 ​

POST /v5/user/update-sub-api   Copy
### 請求參數 ​

| 參數 | 是否必須 | 類型 | 說明 |
| --- | --- | --- | --- |
| apikey | false | string | 子帳戶的api key 當您要使用母帳戶來管理子帳戶的key時, 該字段必傳 如果您是用對應的子帳戶api key修改本身, 該字段請不要傳入, 否則報錯 |
| readOnly | false | integer | 0 (默認)：可讀可寫. 1 ：只讀 |
| ips | false | string | 綁定IP. 比如: "192.168.0.1,192.168.0.2" 注意: 不傳參數ips 或者入参值為 "*" 意味著不綁定 不綁定IP的api key將有 90天的有效期限 一旦帳戶密碼做了修改，帳戶下的非永久api key將在 7天後失效 |
| permissions | false | Object | 勾選api key權限. 如果不修改權限, 則不要傳入該參數 |
| > ContractTrade | false | array | 合約. ["Order","Position"] |
| > Spot | false | array | 現貨. ["SpotTrade"] |
| > Wallet | false | array | 錢包. ["AccountTransfer","SubMemberTransferList"] |
| > Options | false | array | USDC合約和期權. ["OptionsTrade"] |
| > Derivatives | false | array | 統一帳戶權限. ["DerivativesTrade"] |
| > Exchange | false | array | 兌換. ["ExchangeHistory"] |
| > Earn | false | array | 理財產品的權限 ["Earn"] |

### 返回參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| id | string | 唯一id. 內部使用 |
| note | string | 備註 |
| apiKey | string | api key |
| readOnly | integer | 0 ：可讀可寫. 1 ：只讀 |
| secret | string | 總是 "" |
| permissions | Object | 權限類型 |
| > ContractTrade | array | 合約交易的權限 |
| > Spot | array | 現貨交易的權限 |
| > Wallet | array | 錢包的權限 |
| > Options | array | USDC合約和期權 |
| > Derivatives | array | 統一帳戶權限 |
| > Exchange | array | 兌換的權限 |
| > Earn | array | 理財產品的權限 ["Earn"] |
| > BlockTrade | array | 子帳戶暫不支持，總是[] |
| > FiatP2P | array | 子帳戶暫不支持，總是[] |
| > FiatBybitPay | array | 子帳戶暫不支持，總是[] |
| > FiatConvertBroker | array | 子帳戶暫不支持，總是[] |
| > Affiliate | array | 子帳戶暫不支持，總是[] |
| > NFT | array | 廢棄 , 總是[] |
| > CopyTrading | array | 廢棄 , 總是[] |
| ips | array | IP綁定 |

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
POST /v5/user/update-sub-api HTTP/1.1Host: api.bybit.comX-BAPI-SIGN: XXXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1676431795752X-BAPI-RECV-WINDOW: 5000Content-Type: application/json{    "readOnly": 0,    "ips": "*",    "permissions": {            "ContractTrade": [],            "Spot": [                "SpotTrade"            ],            "Wallet": [                "AccountTransfer"            ],            "Options": [],            "CopyTrading": [],            "BlockTrade": [],            "Exchange": [],            "NFT": []        }}
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(    testnet=True,    api_key="xxxxxxxxxxxxxxxxxx",    api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",)print(session.modify_sub_api_key(    readOnly=0,    ips=["*"],    permissions={            "ContractTrade": [],            "Spot": [                "SpotTrade"            ],            "Wallet": [                "AccountTransfer"            ],            "Options": [],            "Derivatives": [],            "CopyTrading": [],            "BlockTrade": [],            "Exchange": [],            "NFT": []        }))
```

 

```codeBlockLines_e6Vv
const { RestClientV5 } = require('bybit-api');const client = new RestClientV5({  testnet: true,  key: 'xxxxxxxxxxxxxxxxxx',  secret: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',});client  .updateSubApiKey({    readOnly: 0,    ips: ['*'],    permissions: {      ContractTrade: [],      Spot: ['SpotTrade'],      Wallet: ['AccountTransfer'],      Options: [],      Derivatives: [],      CopyTrading: [],      BlockTrade: [],      Exchange: [],      NFT: [],    },  })  .then((response) => {    console.log(response);  })  .catch((error) => {    console.error(error);  });
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "",    "result": {        "id": "16651472",        "note": "testxxx",        "apiKey": "xxxxxx",        "readOnly": 0,        "secret": "",        "permissions": {            "ContractTrade": [],            "Spot": [                "SpotTrade"            ],            "Wallet": [                "AccountTransfer"            ],            "Options": [],            "Derivatives": [],            "CopyTrading": [],            "BlockTrade": [],            "Exchange": [],            "NFT": []        },        "ips": [            "*"        ]    },    "retExtInfo": {},    "time": 1676431796263}
```

 

- HTTP 請求
- 請求參數
- 返回參數
- 請求示例
- 響應示例