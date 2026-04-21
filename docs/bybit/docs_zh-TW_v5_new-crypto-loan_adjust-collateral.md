[跳至主要内容](#)

本頁導覽

您可以增加或減少質押金額. 選擇減少時, 請先確認 允許減少的最大質押數量

> 權限: "現貨"  頻率: 1次/秒

信息

- 調整的質押數量會在資金帳戶進行返還或者扣減

### HTTP 請求 ​

POST /v5/crypto-loan-common/adjust-ltv   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| currency | true | string | 質押幣種 |
| amount | true | string | 調整金額 |
| direction | true | string | 0 : 增加質押金; 1 : 減少質押金 |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| adjustId | long | 質押金調整交易ID |

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
POST /v5/crypto-loan-common/adjust-ltv HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXXX-BAPI-API-KEY: XXXXXXX-BAPI-TIMESTAMP: 1752627997649X-BAPI-RECV-WINDOW: 5000Content-Type: application/jsonContent-Length: 69{    "currency": "BTC",    "amount": "0.08",    "direction": "1"}
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(    testnet=True,    api_key="xxxxxxxxxxxxxxxxxx",    api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",)print(session.adjust_collateral_amount_new_crypto_loan(    currency="BTC",    amount="0.08",    direction="1",))
```

 

```codeBlockLines_e6Vv

```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "ok",    "result": {        "adjustId": 27511    },    "retExtInfo": {},    "time": 1752627997915}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例