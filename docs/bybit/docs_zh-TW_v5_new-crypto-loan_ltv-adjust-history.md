[跳至主要内容](#)

本頁導覽

查詢增減質押金的操作歷史

> 權限: "現貨"  頻率: 5次/秒

### HTTP 請求 ​

GET /v5/crypto-loan-common/adjustment-history   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| adjustId | false | string | 質押金調整操作ID |
| collateralCurrency | false | string | 質押幣種 |
| limit | false | string | 每頁數量限制. [ 1 , 100 ] . 默認: 10 |
| cursor | false | string | 游標，用於分頁 |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| list | array | Object |
| > collateralCurrency | string | 抵押幣種 |
| > amount | string | 金額 |
| > adjustId | long | 抵押調整交易 ID |
| > adjustTime | long | 調整時間戳 |
| > preLTV | string | 調整前質押率（LTV） |
| > afterLTV | string | 調整後質押率（LTV） |
| > direction | integer | 調整方向， 0 : 增加抵押； 1 : 減少抵押 |
| > status | integer | 調整狀態， 1 : 成功； 2 : 處理中； 3 : 失敗 |
| nextPageCursor | string | 下一頁游標 |

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
GET /v5/crypto-loan-common/adjustment-history?limit=2&collateralCurrency=BTC HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXXX-BAPI-API-KEY: XXXXXXX-BAPI-TIMESTAMP: 1752628288472X-BAPI-RECV-WINDOW: 5000
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(    testnet=True,    api_key="xxxxxxxxxxxxxxxxxx",    api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",)print(session.get_ltv_adjustment_history_new_crypto_loan(    limit="2",    collateralCurrency="BTC",))
```

 

```codeBlockLines_e6Vv

```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "ok",    "result": {        "list": [            {                "adjustId": 27511,                "adjustTime": 1752627997907,                "afterLTV": "0.813743",                "amount": "0.08",                "collateralCurrency": "BTC",                "direction": 1,                "preLTV": "0.524602",                "status": 1            },            {                "adjustId": 27491,                "adjustTime": 1752218558913,                "afterLTV": "0.41983",                "amount": "0.03",                "collateralCurrency": "BTC",                "direction": 1,                "preLTV": "0.372314",                "status": 1            }        ],        "nextPageCursor": "27491"    },    "retExtInfo": {},    "time": 1752628288732}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例