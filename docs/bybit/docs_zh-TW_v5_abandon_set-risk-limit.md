[跳至主要内容](#)

本頁導覽

由於Bybit在2024年3月12日上線了自動調整risk limit功能, 詳情請見 這裡 , 因此儘管接口能調通, 但是沒有任何意義

### HTTP 請求 ​

POST /v5/position/set-risk-limit   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| category | true | string | 產品類型 統一帳戶: linear , inverse 經典帳戶: linear , inverse . 這裡 category 字段不參與業務邏輯，僅做路由使用 |
| symbol | true | string | 合約名稱 |
| riskId | true | integer | 風險限額Id |
| positionIdx | false | integer | 倉位標識，用於標識不同倉位, 雙向持倉模式下，該字段 必傳 0 : 單向持倉模式 1 : 買側雙向持倉模式 2 : 賣側雙向持倉模式 |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| category | string | 產品類型 |
| riskId | integer | 風險限額Id |
| riskLimitValue | string | 風險限額Id對應的風險限額 |

[運行實例 >>](/docs/zh-TW/api-explorer/v5/position/set-risk-limit)
---

### 請求示例 ​

- HTTP
- Python
- Java
- Node.js

```codeBlockLines_e6Vv
POST /v5/position/set-risk-limit HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1672282269774X-BAPI-RECV-WINDOW: 5000Content-Type: application/json{    "category": "linear",    "symbol": "BTCUSDT",    "riskId": 4,    "positionIdx": null}
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(    testnet=True,    api_key="xxxxxxxxxxxxxxxxxx",    api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",)print(session.set_risk_limit(    category="linear",    symbol="BTCUSDT",    riskId=4,))
```

 

```codeBlockLines_e6Vv
import com.bybit.api.client.domain.*;import com.bybit.api.client.domain.position.*;import com.bybit.api.client.domain.position.request.*;import com.bybit.api.client.service.BybitApiClientFactory;var client = BybitApiClientFactory.newInstance().newAsyncPositionRestClient();var setRiskLimitRequest = PositionDataRequest.builder().category(CategoryType.LINEAR).symbol("BTCUSDT").riskId(4).build();client.setRiskLimit(setRiskLimitRequest, System.out::println);
```

 

```codeBlockLines_e6Vv
const { RestClientV5 } = require('bybit-api');const client = new RestClientV5({    testnet: true,    key: 'xxxxxxxxxxxxxxxxxx',    secret: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',});client    .setRiskLimit({        category: 'linear',        symbol: 'BTCUSDT',        riskId: 4,    })    .then((response) => {        console.log(response);    })    .catch((error) => {        console.error(error);    });
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "OK",    "result": {        "riskId": 4,        "riskLimitValue": "8000000",        "category": "linear"    },    "retExtInfo": {},    "time": 1672282270571}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例