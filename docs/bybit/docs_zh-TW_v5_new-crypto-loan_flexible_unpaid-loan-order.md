[跳至主要内容](#)

本頁導覽

> 權限: "現貨"  頻率: 5次/秒

### HTTP 請求 ​

GET /v5/crypto-loan-flexible/ongoing-coin   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| loanCurrency | false | string | 借款幣種 |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| list | array | Object |
| > hourlyInterestRate | string | 最新每小時彈性利率 |
| > loanCurrency | string | 借款幣種 |
| > totalDebt | string | 未償還本金與利息總額 |
| > unpaidAmount | string | 未償還本金 |
| > unpaidInterest | string | 未償還利息 |

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
GET /v5/crypto-loan-flexible/ongoing-coin?loanCurrency=BTC HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXXX-BAPI-API-KEY: XXXXXXX-BAPI-TIMESTAMP: 1752570124973X-BAPI-RECV-WINDOW: 5000
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(    testnet=True,    api_key="xxxxxxxxxxxxxxxxxx",    api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",)print(session.get_flexible_loans_flexible_crypto_loan(    loanCurrency="BTC",))
```

 

```codeBlockLines_e6Vv

```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "ok",    "result": {        "list": [            {                "hourlyInterestRate": "0.0000018847396",                "loanCurrency": "ETH",                "totalDebt": "0.10000019",                "unpaidAmount": "0.1",                "unpaidInterest": "0.00000019"            }        ]    },    "retExtInfo": {},    "time": 1760452029499}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例