[跳至主要内容](#)

本頁導覽

### HTTP 請求 ​

POST /v5/broker/award/info   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| id | true | string | 代金券ID |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| id | string | 代金券ID |
| coin | string | 幣種 |
| amountUnit | string | 計價單位 AWARD_AMOUNT_UNIT_USD AWARD_AMOUNT_UNIT_COIN |
| productLine | string | 業務線 |
| subProductLine | string | 子業務線 |
| totalAmount | Object | 代金券總金額 |
| usedAmount | string | 代金券已發出金額 |

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
POST /v5/broker/award/info HTTP/1.1Host: api.bybit.comX-BAPI-SIGN: XXXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1726107086048X-BAPI-RECV-WINDOW: 5000Content-Type: application/jsonContent-Length: 22{    "id": "80209"}
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(    testnet=True,    api_key="xxxxxxxxxxxxxxxxxx",    api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",)print(session.get_voucher_spec(    id="80209",))
```

 

```codeBlockLines_e6Vv
const { RestClientV5 } = require('bybit-api');const client = new RestClientV5({  testnet: true,  key: 'xxxxxxxxxxxxxxxxxx',  secret: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',});client  .getBrokerVoucherSpec({    accountId: '5714139',    awardId: '189528',    specCode: 'demo000',    withUsedAmount: false,})  .then((response) => {    console.log(response);  })  .catch((error) => {    console.error(error);  });
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "",    "result": {        "id": "80209",        "coin": "USDT",        "amountUnit": "AWARD_AMOUNT_UNIT_USD",        "productLine": "PRODUCT_LINE_CONTRACT",        "subProductLine": "SUB_PRODUCT_LINE_CONTRACT_DEFAULT",        "totalAmount": "10000",        "usedAmount": "100"    },    "retExtInfo": {},    "time": 1726107086313}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例