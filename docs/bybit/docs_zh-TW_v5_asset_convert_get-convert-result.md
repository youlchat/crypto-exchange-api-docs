[跳至主要内容](#)

本頁導覽

信息

- 您可以通過quoteTxId指定查詢某筆被確認的報價單
- 確保傳入匹配的錢包類型和報價單號, 否則會查不到

### HTTP 請求 ​

GET /v5/asset/exchange/convert-result-query   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| quoteTxId | true | string | 報價單號 |
| accountType | true | string | 錢包類型 |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| result | object |  |
| > accountType | string | 錢包類型 |
| > exchangeTxId | string | 報價單ID, 和quoteTxId保持一致 |
| > userId | string | 用戶ID |
| > fromCoin | string | 兌出幣種 |
| > fromCoinType | string | 兌出幣種類型. crypto |
| > toCoin | string | 兌入幣種 |
| > toCoinType | string | 兌入幣種類型. crypto |
| > fromAmount | string | 兌出幣種數量 |
| > toAmount | string | 兌入幣種數量 |
| > exchangeStatus | string | 兌換狀態 init processing success failure |
| > extInfo | object | 保留字段, 當前可忽略 |
| > convertRate | string | 兌換率 |
| > createdAt | string | 報價單創建時間 |

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
GET /v5/asset/exchange/convert-result-query?quoteTxId=10100108106409343501030232064&accountType=eb_convert_funding HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1720073659847X-BAPI-RECV-WINDOW: 5000
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(    testnet=True,    api_key="xxxxxxxxxxxxxxxxxx",    api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",)print(session.get_convert_status(    accountType="eb_convert_funding",    quoteTxId="10100108106409343501030232064",))
```

 

```codeBlockLines_e6Vv
const { RestClientV5 } = require('bybit-api');const client = new RestClientV5({  testnet: true,  key: 'xxxxxxxxxxxxxxxxxx',  secret: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',});client  .getConvertStatus({    quoteTxId: 'quoteTransactionId',    accountType: 'eb_convert_funding',  })  .then((response) => {    console.log(response);  })  .catch((error) => {    console.error(error);  });
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "ok",    "result": {        "result": {            "accountType": "eb_convert_funding",            "exchangeTxId": "10100108106409343501030232064",            "userId": "XXXXX",            "fromCoin": "ETH",            "fromCoinType": "crypto",            "fromAmount": "0.1",            "toCoin": "BTC",            "toCoinType": "crypto",            "toAmount": "0.00534882723991",            "exchangeStatus": "success",            "extInfo": {},            "convertRate": "0.0534882723991",            "createdAt": "1720071899995"        }    },    "retExtInfo": {},    "time": 1720073660696}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例