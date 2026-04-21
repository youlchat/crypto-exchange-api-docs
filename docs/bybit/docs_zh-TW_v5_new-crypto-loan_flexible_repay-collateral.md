[跳至主要内容](#)

本頁導覽

> 權限: "現貨"  頻率: 1次/秒

信息

- 優先還款利息，再還款本金。
- 單筆還款金額有限制, 在使用抵押品還款前, 請仔細閱讀該 公告
- 使用抵押物還款時，Bybit 將收取還款手續費。適用的手續費率為抵押資產和債務資產的還款手續費率中較高的一個。
您可以調此接口： 按資產查看手續費率 取得"reapyFee"，其中"pledgeEnable"= 1，以查看各幣種的還款手續費率。

### HTTP 請求 ​

POST /v5/crypto-loan-flexible/repay-collateral   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| loanCurrency | true | string | 借款幣種 |
| collateralCoin | true | string | 抵押品幣種: 多個抵押品幣種使用英文逗號分開 |
| amount | true | string | 還款金額 |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| 參數 | 類型 | 說明 |

無

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
POST /v5/crypto-loan-flexible/repay-collateral HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXXX-BAPI-API-KEY: XXXXXXX-BAPI-TIMESTAMP: 1752569628364X-BAPI-RECV-WINDOW: 5000Content-Type: application/jsonContent-Length: 52{  "loanCurrency": "USDT",  "amount": "500",  "collateralCoin":"BTC"}
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(    testnet=True,    api_key="xxxxxxxxxxxxxxxxxx",    api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",)print(session.collateral_repayment_flexible_crypto_loan(    loanCurrency="USDT",    amount="500",    collateralCoin="BTC",))
```

 

```codeBlockLines_e6Vv

```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "ok",    "result": {},    "retExtInfo": {},    "time": 1756971550401}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例