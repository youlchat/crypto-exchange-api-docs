[跳至主要内容](#)

本頁導覽

查詢USDT等值小於10 USDT的小額資產幣種，並確保每筆兌換交易的總金額在1.0e-8至200 USDT之間。

信息

- API密鑰權限: Convert
- API速率限制: 10 req /s

### HTTP 請求 ​

GET /v5/asset/covert/small-balance-list   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| accountType | true | string | 錢包類型 eb_convert_uta ，僅支持統一錢包 |
| fromCoin | false | string | 源幣種 |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| smallAssetCoins | array < object > | 小額資產信息 |
| > fromCoin | string | 源幣種 |
| > supportConvert | integer | 1 : 支持, 2 : 不支持 |
| > availableBalance | string | 可用餘額, 該餘額可能比實際可轉換餘額要大 |
| > baseValue | string | USDT等值金額 |
| > toAmount | string | 忽略 ，保留字段 |
| > exchangeRate | string | 忽略 ，保留字段 |
| > feeInfo | null | 忽略 ，保留字段 |
| > taxFeeInfo | null | 忽略 ，保留字段 |
| supportToCoins | array | 支持的目標幣種，例如 ["MNT","USDT","USDC"] |

### 請求示例 ​

- HTTP
- Python

```codeBlockLines_e6Vv
GET /v5/asset/covert/small-balance-list?fromCoin=XRP&accountType=eb_convert_uta HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXXX-BAPI-API-KEY: XXXXXXX-BAPI-TIMESTAMP: 1766125546001X-BAPI-RECV-WINDOW: 5000
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(    testnet=True,    api_key="xxxxxxxxxxxxxxxxxx",    api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",)print(session.get_small_balance_coins(    fromCoin="XRP",    accountType="eb_convert_uta",))
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "ok",    "result": {        "smallAssetCoins": [            {                "fromCoin": "XRP",                "supportConvert": 1,                "availableBalance": "0.0002",                "baseValue": "0.00036554008",                "toCoin": "",                "toAmount": "",                "exchangeRate": "",                "feeInfo": null,                "taxFeeInfo": null            }        ],        "supportToCoins": [            "MNT",            "USDT",            "USDC"        ]    },    "retExtInfo": {},    "time": 1766125546274}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例