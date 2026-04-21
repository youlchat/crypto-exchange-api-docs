[跳至主要内容](#)

本頁導覽

獲取幣種信息，包括鏈信息，是否可充可提

### HTTP 請求 ​

GET /v5/asset/coin/query-info   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| coin | false | string | 幣種 |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| rows | array | Object |
| > name | integer | 幣種名稱 |
| > coin | string | 幣種 |
| > remainAmount | string | 單筆提現最大數量 |
| > chains | array | Object |
| >> chain | string | 鏈名 |
| >> chainType | string | 鏈類型 |
| >> confirmation | string | 充值上賬確認數, 當到達該高度, 資金可用於交易 |
| >> withdrawFee | string | 提現手續費. 如果提現費為空，則表示該幣不支持提現 |
| >> depositMin | string | 最小充值數量 |
| >> withdrawMin | string | 最小提現數量 |
| >> minAccuracy | string | 充提幣的最小精度 |
| >> chainDeposit | string | 幣鏈是否可充值. 0 : 暫停. 1 : 正常 |
| >> chainWithdraw | string | 幣鏈是否可提幣. 0 : 暫停. 1 : 正常 |
| >> withdrawPercentageFee | string | 提現手續費百分比. 該字段的值是實際數字，即0.022表示為2.2% |
| >> contractAddress | string | 合約地址. "" 表示沒有合約地址 |
| >> safeConfirmNumber | string | 風險高度數, 當入金抵達這個高度後, 風險完全解鎖, USD等值的資金允許提走 |

[運行實例 >>](/docs/zh-TW/api-explorer/v5/asset/coin-info)
---

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
GET /v5/asset/coin/query-info?coin=ETH HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1672194580887X-BAPI-RECV-WINDOW: 5000
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(    testnet=True,    api_key="xxxxxxxxxxxxxxxxxx",    api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",)print(session.get_coin_info(    coin="ETH",))
```

 

```codeBlockLines_e6Vv
const { RestClientV5 } = require('bybit-api');const client = new RestClientV5({  testnet: true,  key: 'xxxxxxxxxxxxxxxxxx',  secret: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',});client  .getCoinInfo('ETH')  .then((response) => {    console.log(response);  })  .catch((error) => {    console.error(error);  });
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "success",    "result": {        "rows": [            {                "name": "MNT",                "coin": "MNT",                "remainAmount": "10000000",                "chains": [                    {                        "chainType": "Ethereum",                        "confirmation": "6",                        "withdrawFee": "3",                        "depositMin": "0",                        "withdrawMin": "3",                        "chain": "ETH",                        "chainDeposit": "1",                        "chainWithdraw": "1",                        "minAccuracy": "8",                        "withdrawPercentageFee": "0",                        "contractAddress": "0x3c3a81e81dc49a522a592e7622a7e711c06bf354",                        "safeConfirmNumber": "65"                    },                    {                        "chainType": "Mantle Network",                        "confirmation": "100",                        "withdrawFee": "0",                        "depositMin": "0",                        "withdrawMin": "10",                        "chain": "MANTLE",                        "chainDeposit": "1",                        "chainWithdraw": "1",                        "minAccuracy": "8",                        "withdrawPercentageFee": "0",                        "contractAddress": "",                         "safeConfirmNumber": "100"                    }                ]            }        ]    },    "retExtInfo": {},    "time": 1736395486989}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例