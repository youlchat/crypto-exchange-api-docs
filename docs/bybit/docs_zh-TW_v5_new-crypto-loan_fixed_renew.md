[跳至主要内容](#)

本頁導覽

> 權限: "現貨"  頻率: 1次/秒

信息

- 借款發放到資金帳戶
- 質押金將從資金帳戶扣減, 因此確保資金帳戶有足額質押幣種
- 此接口可讓您重新借入先前已償還的本金。續借金額就是之前這筆貸款還款的金額

### HTTP 請求 ​

POST /v5/crypto-loan-fixed/renew   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| loanId | true | string | 貸款ID |
| collateralList | false | array < object > | 抵押幣種清單，最多支持陣列中放入 100 種幣種 |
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
POST /v5/crypto-loan-fixed/renew HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXXX-BAPI-API-KEY: XXXXXXX-BAPI-TIMESTAMP: 1752633649752X-BAPI-RECV-WINDOW: 5000Content-Type: application/jsonContent-Length: 208{    "loanId": "2364",    "collateralList": {"currency": "ETH","amount": "1"}}
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(    testnet=True,    api_key="xxxxxxxxxxxxxxxxxx",    api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",)print(session.renew_fixed_crypto_loan(    loanId="2364",    collateralList={        "currency": "ETH",        "amount": "1",    },))
```

 

```codeBlockLines_e6Vv

```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "ok",    "result": {        "orderId": 49    },    "retExtInfo": {},    "time": 1764142142931}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例