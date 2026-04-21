[跳至主要内容](#)

本頁導覽

> 權限: "現貨交易"

信息

- 借款發放到資金帳戶
- 質押金將從資金帳戶扣減, 因此確保資金帳戶有足額質押幣種

### HTTP 請求 ​

POST /v5/crypto-loan/borrow   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| loanCurrency | true | string | 借貸幣種 |
| loanAmount | false | string | 借貸金額 當抵押金額未填時, 該字段 必填 |
| loanTerm | false | string | 借貸期限 活期: 傳 null 或者不傳字段 定期: 7 , 14 , 30 , 90 , 180 天 |
| collateralCurrency | true | string | 質押幣種 |
| collateralAmount | false | string | 質押金額 當借貸金額未填時, 該字段 必填 |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| orderId | string | 借貸訂單ID |

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
POST /v5/crypto-loan/borrow HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1728629356551X-BAPI-RECV-WINDOW: 5000Content-Type: application/jsonContent-Length: 140{    "loanCurrency": "USDT",    "loanAmount": "550",    "collateralCurrency": "BTC",    "loanTerm": null,    "collateralAmount": null}
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(    testnet=True,    api_key="xxxxxxxxxxxxxxxxxx",    api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",)print(session.borrow_crypto_loan(        loanCurrency="USDT",        loanAmount="550",        collateralCurrency="BTC",        loanTerm=None,        collateralAmount=None,))
```

 

```codeBlockLines_e6Vv
const { RestClientV5 } = require('bybit-api');const client = new RestClientV5({  testnet: true,  key: 'xxxxxxxxxxxxxxxxxx',  secret: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',});client  .borrowCryptoLoan({    loanCurrency: 'USDT',    loanAmount: '550',    collateralCurrency: 'BTC',    loanTerm: null,    collateralAmount: null,  })  .then((response) => {    console.log(response);  })  .catch((error) => {    console.error(error);  });
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "request.success",    "result": {        "orderId": "1794267532472646144"    },    "retExtInfo": {},    "time": 1728629357820}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例