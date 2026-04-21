[跳至主要内容](#)

本頁導覽

> 權限: "現貨"  頻率: 1次/秒

信息

- 借款發放到資金帳戶
- 質押金將從資金帳戶扣減, 因此確保資金帳戶有足額質押幣種

### HTTP 請求 ​

POST /v5/crypto-loan-fixed/borrow   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| orderCurrency | true | string | 借入幣種 |
| orderAmount | true | string | 借入金額 |
| annualRate | true | string | 可自訂年利率，例如 0.02 表示 2% |
| term | true | string | 固定期限 7 : 7 天； 14 : 14 天； 30 : 30 天； 90 : 90 天； 180 : 180 天 |
| autoRepay | false | string | 已廢棄。啟用「自動還款」可在借款訂單到期時，自動使用資金帳戶中的資產還款，以避免逾期罰款。請確保資金帳戶中有足夠金額，以避免自動還款失敗。  "true" ：啟用，預設值； "false" ：停用 |
| repayType | false | string | 1 :自動還款. (默认值); 啟用「自動還款」可在藉款訂單到期時，自動使用資金帳戶中的資產還款，以避免逾期罰款; 2 :轉活期; |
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
POST /v5/crypto-loan-fixed/borrow HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXXX-BAPI-API-KEY: XXXXXXX-BAPI-TIMESTAMP: 1752633649752X-BAPI-RECV-WINDOW: 5000Content-Type: application/jsonContent-Length: 208{    "orderCurrency": "ETH",    "orderAmount": "1.5",    "annualRate": "0.022",    "term": "30",    "autoRepay": "true",    "collateralList": {        "currency": "BTC",        "amount": "0.1"    }}
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(    testnet=True,    api_key="xxxxxxxxxxxxxxxxxx",    api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",)print(session.borrow_fixed_crypto_loan(    loanCurrency="ETH",    loanAmount="1.5",    annualRate="0.022",    term="30",    autoRepay="true",    collateralList={        "currency": "BTC",        "amount": "0.1",    },))
```

 

```codeBlockLines_e6Vv

```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "ok",    "result": {        "orderId": "13007"    },    "retExtInfo": {},    "time": 1752633650147}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例