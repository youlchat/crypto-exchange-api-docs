[跳至主要内容](#)

本頁導覽

信息

- 使用經紀商的母帳戶進行查詢

> API頻率: 10次/秒

### HTTP 請求 ​

GET /v5/broker/account-info   Copy
### 請求參數 ​

無

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| subAcctQty | string | 已創建的子帳戶數量 |
| maxSubAcctQty | string | 允許創建的子帳戶數量上限 |
| baseFeeRebateRate | Object | 基礎費率返佣 |
| > spot | string | 現貨交易基礎費率返佣, 例如, 10.00% |
| > derivatives | string | 期貨交易基礎費率返佣, 例如, 10.00% |
| markupFeeRebateRate | Object | 加點費率返佣 |
| > spot | string | 現貨交易加點費率返佣, 例如, 10.00% |
| > derivatives | string | 期貨交易加點費率返佣, 例如, 10.00% |
| > convert | string | 閃兌加點費率返佣, 例如, 10.00% |
| ts | string | 系統時間戳 (毫秒) |

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
GET /v5/broker/account-info HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1701399431920X-BAPI-RECV-WINDOW: 5000Content-Type: application/json
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(    testnet=True,    api_key="xxxxxxxxxxxxxxxxxx",    api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",)print(session.get_exchange_broker_account_info())
```

 

```codeBlockLines_e6Vv
const { RestClientV5 } = require('bybit-api');const client = new RestClientV5({  testnet: true,  key: 'xxxxxxxxxxxxxxxxxx',  secret: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',});client  .getExchangeBrokerAccountInfo()  .then((response) => {    console.log(response);  })  .catch((error) => {    console.error(error);  });
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "success",    "result": {        "subAcctQty": "2",        "maxSubAcctQty": "20",        "baseFeeRebateRate": {            "spot": "10.0%",            "derivatives": "10.0%"        },        "markupFeeRebateRate": {            "spot": "6.00%",            "derivatives": "9.00%",            "convert": "3.00%"        },        "ts": "1701395633402"    },    "retExtInfo": {},    "time": 1701395633403}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例