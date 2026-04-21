[跳至主要内容](#)

本頁導覽

> 權限: "現貨"  頻率: 5次/秒

### HTTP 請求 ​

GET /v5/crypto-loan-flexible/repayment-history   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| repayId | false | string | 還款訂單ID |
| loanCurrency | false | string | 借款幣種 |
| limit | false | string | 每頁數量限制. [ 1 , 100 ] . 默認: 10 |
| cursor | false | string | 游標，用於分頁 |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| list | array | Object |
| > loanCurrency | string | 借款幣種 |
| > repayAmount | string | 還款金額 |
| > repayId | string | 還款交易 ID |
| > repayStatus | integer | 還款狀態， 1 : 成功； 2 : 處理中； 3 : 失敗 |
| > repayTime | long | 還款時間戳 |
| > repayType | integer | 還款類型， 1 : 用戶還款； 2 : 強制平倉還款； 5 : 下架還款； 6 : 延期強平還款； 7 : 兌幣還款 |
| nextPageCursor | string | 下一頁游標 |

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
GET /v5/crypto-loan-flexible/repayment-history?loanCurrency=BTC HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXXX-BAPI-API-KEY: XXXXXXX-BAPI-TIMESTAMP: 1752570746227X-BAPI-RECV-WINDOW: 5000
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(    testnet=True,    api_key="xxxxxxxxxxxxxxxxxx",    api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",)print(session.get_repayment_history_flexible_crypto_loan(    loanCurrency="BTC",))
```

 

```codeBlockLines_e6Vv

```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "ok",    "result": {        "list": [            {                "loanCurrency": "BTC",                "repayAmount": "0.007",                "repayId": "1773",                "repayStatus": 1,                "repayTime": 1752570731274,                "repayType": 1            },            {                "loanCurrency": "BTC",                "repayAmount": "0.006",                "repayId": "1772",                "repayStatus": 1,                "repayTime": 1752570726038,                "repayType": 1            },            {                "loanCurrency": "BTC",                "repayAmount": "0.005",                "repayId": "1771",                "repayStatus": 1,                "repayTime": 1752569614528,                "repayType": 1            }        ],        "nextPageCursor": "1769"    },    "retExtInfo": {},    "time": 1752570745493}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例