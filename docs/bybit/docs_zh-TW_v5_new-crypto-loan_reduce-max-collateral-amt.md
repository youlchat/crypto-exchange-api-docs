[跳至主要内容](#)

本頁導覽

查詢某個借貸訂單允許的最大可減少質押金額

> 權限: "現貨"  頻率: 5次/秒

### HTTP 請求 ​

GET /v5/crypto-loan-common/max-collateral-amount   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| currency | true | string | 質押幣種 |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| maxCollateralAmount | string | 最大可減少金額 |

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
GET /v5/crypto-loan-common/max-collateral-amount?currency=BTC HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXXX-BAPI-API-KEY: XXXXXXX-BAPI-TIMESTAMP: 1752627687351X-BAPI-RECV-WINDOW: 5000
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(    testnet=True,    api_key="xxxxxxxxxxxxxxxxxx",    api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",)print(session.get_max_allowed_collateral_reduction_amount_new_crypto_loan(    collateralCurrency="BTC",))
```

 

```codeBlockLines_e6Vv

```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "ok",    "result": {        "maxCollateralAmount": "0.08585184"    },    "retExtInfo": {},    "time": 1752627687596}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例