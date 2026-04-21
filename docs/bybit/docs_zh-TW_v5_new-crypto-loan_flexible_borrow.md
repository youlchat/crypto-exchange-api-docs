[跳至主要内容](#)

本頁導覽

> 權限: "現貨"  頻率: 1次/秒

信息

- 借款發放到資金帳戶
- 質押金將從資金帳戶扣減, 因此確保資金帳戶有足額質押幣種

### HTTP 請求 ​

POST /v5/crypto-loan-flexible/borrow   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| loanCurrency | true | string | 借款幣種名稱 |
| loanAmount | true | string | 借款金額 |
| collateralList | false | array < object > | 抵押幣種清單，最多支持放入 100 種幣種 |
| > currency | false | string | 用於抵押的幣種 |
| > amount | false | string | 抵押金額 |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| orderId | string | 借款單ID |

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
POST /v5/crypto-loan-flexible/borrow HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXXX-BAPI-API-KEY: XXXXXXX-BAPI-TIMESTAMP: 1752569210041X-BAPI-RECV-WINDOW: 5000Content-Type: application/jsonContent-Length: 244{    "loanCurrency": "BTC",    "loanAmount": "0.1",    "collateralList": [        {            "currency": "USDT",            "amount": "1000"        },        {            "currency": "ETH",            "amount": "1"        }    ]}
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(    testnet=True,    api_key="xxxxxxxxxxxxxxxxxx",    api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",)print(session.borrow_flexible_crypto_loan(    loanCurrency="BTC",    loanAmount="0.1",    collateralList=[        {            "currency": "USDT",            "amount": "1000"        },        {            "currency": "ETH",            "amount": "1"        }    ]))
```

 

```codeBlockLines_e6Vv

```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "ok",    "result": {        "orderId": "1363"    },    "retExtInfo": {},    "time": 1752569209682}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例