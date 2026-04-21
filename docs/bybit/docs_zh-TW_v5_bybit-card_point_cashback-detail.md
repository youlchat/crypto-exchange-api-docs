[跳至主要内容](#)

本頁導覽

查詢指定卡片獎勵訂單的 cashback 返現明細，包含積分數、返現金額、幣種及訂單狀態等。

### HTTP 請求 ​

POST /v5/card/reward/point/cashback/detail   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| bizTxnId | true | string | 訂單號 |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| retCode | integer | 業務返回碼。 0 : 成功；非零: 失敗 |
| retMsg | string | 返回消息 |
| result | object |  |
| > points | string | 積分數 |
| > amt | string | 返現金額 |
| > ccy | string | 幣種 |
| > ccyType | string | 幣種類型。 FIAT : 法幣， CRYPTO : 數字貨幣 |
| > createTime | string | 創建時間 |
| > bizTxnId | string | 訂單號 |
| > sourceId | integer | 卡券 ID |
| > sourceCode | string | 外部訂單號 |
| > orderStatus | integer | 訂單狀態 |
| > orderSubStatus | integer | 訂單子狀態 |
| > orderShowStatus | string | 展示狀態。 NO_PAY : 未支付， ORDER_PENDING_SHOW : 處理中， ORDER_SUCCESS : 成功， ORDER_FAIL : 失敗 |
| > failedBizCode | string | 失敗原因碼 |

---

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
POST /v5/card/reward/point/cashback/detail?bizTxnId=TXN20230101001 HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1672211918471X-BAPI-RECV-WINDOW: 5000
```

 

```codeBlockLines_e6Vv
import requestsurl = "https://api-testnet.bybit.com/v5/card/reward/point/cashback/detail"headers = {    "X-BAPI-API-KEY": "xxxxxxxxxxxxxxxxxx",    "X-BAPI-SIGN": "XXXXX",    "X-BAPI-TIMESTAMP": "1672211918471",    "X-BAPI-RECV-WINDOW": "5000"}params = {    "bizTxnId": "TXN20230101001"}response = requests.post(url, headers=headers, params=params)print(response.json())
```

 

```codeBlockLines_e6Vv
const axios = require('axios');const url = 'https://api-testnet.bybit.com/v5/card/reward/point/cashback/detail';const headers = {  'X-BAPI-API-KEY': 'xxxxxxxxxxxxxxxxxx',  'X-BAPI-SIGN': 'XXXXX',  'X-BAPI-TIMESTAMP': '1672211918471',  'X-BAPI-RECV-WINDOW': '5000'};const params = { bizTxnId: 'TXN20230101001' };axios.post(url, {}, { headers, params })  .then(response => console.log(response.data))  .catch(error => console.error(error));
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "OK",    "result": {        "points": "500",        "amt": "1.00",        "ccy": "USDT",        "ccyType": "CRYPTO",        "createTime": "2023-01-01 12:00:00",        "bizTxnId": "TXN20230101001",        "sourceId": 12345,        "sourceCode": "ORD20230101001",        "orderStatus": 1,        "orderSubStatus": 0,        "orderShowStatus": "ORDER_SUCCESS",        "failedBizCode": ""    },    "retExtInfo": {},    "time": 1672211918471}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例