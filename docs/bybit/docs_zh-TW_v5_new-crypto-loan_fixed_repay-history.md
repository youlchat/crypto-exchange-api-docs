[跳至主要内容](#)

本頁導覽

> 權限: "現貨"  頻率: 5次/秒

### HTTP 請求 ​

GET /v5/crypto-loan-fixed/repayment-history   Copy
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
| > details | array | Object |
| >> loanCurrency | string | 借款幣種名稱 |
| >> repayAmount | long | 還款金額 |
| >> loanId | string | 借款合約 ID。一筆還款可能涉及多個借款合約。 |
| > loanCurrency | string | 借款幣種名稱 |
| > repayAmount | long | 還款金額 |
| > repayId | string | 還款訂單 ID |
| > repayStatus | integer | 狀態， 1 : 成功； 2 : 處理中； 3 : 失敗 |
| > repayTime | long | 還款時間 |
| > repayType | integer | 還款類型， 1 : 用戶還款； 2 : 強制平倉還款； 3 : 自動還款； 4 : 逾期還款； 5 : 下架還款； 6 : 延期強平還款； 7 : 兌幣還款； 8 : 轉活期還款 |
| nextPageCursor | string | 下一頁游標 |

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
GET /v5/crypto-loan-fixed/repayment-history?repayId=1780 HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXXXX-BAPI-API-KEY: XXXXXXXX-BAPI-TIMESTAMP: 1752714738425X-BAPI-RECV-WINDOW: 5000
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(    testnet=True,    api_key="xxxxxxxxxxxxxxxxxx",    api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",)print(session.get_repayment_history_fixed_crypto_loan(    repayId="1780",))
```

 

```codeBlockLines_e6Vv

```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "ok",    "result": {        "list": [            {                "details": [                    {                        "loanCurrency": "ETH",                        "loanId": "568",                        "repayAmount": "0.1"                    },                    {                        "loanCurrency": "ETH",                        "loanId": "571",                        "repayAmount": "1.4"                    }                ],                "loanCurrency": "ETH",                "repayAmount": "1.5",                "repayId": "1782",                "repayStatus": 1,                "repayTime": 1752717174353,                "repayType": 1            }        ],        "nextPageCursor": "1674"    },    "retExtInfo": {},    "time": 1752717183557}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例