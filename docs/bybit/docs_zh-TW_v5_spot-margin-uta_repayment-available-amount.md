[跳至主要内容](#)

本頁導覽

### HTTP 請求 ​

GET /v5/spot-margin-trade/repayment-available-amount   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| currency | true | string | 幣名稱，僅限大寫 |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| currency | string | 幣名稱，僅限大寫 |
| lossLessRepaymentAmount | string | 還款金額=min(現貨幣可用餘額，借幣金額) |

---

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
GET /v5/spot-margin-trade/repayment-available-amount?currency=BTC HTTP/1.1Host: api.bybit.comX-BAPI-SIGN: XXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1692696840996X-BAPI-RECV-WINDOW: 5000
```

 

```codeBlockLines_e6Vv

```

 

```codeBlockLines_e6Vv

```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "Success",    "result": {        "lossLessRepaymentAmount": "0.02000000",        "currency": "BTC"    },    "retExtInfo": {},    "time": 1756273388821}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例