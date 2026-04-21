[跳至主要内容](#)

本頁導覽

查詢資金費率，每個symbol的資金費率產生週期不同。假設資金費率為8小時，當前時間是UTC12點，則返回的是上一個結算即UTC8點產生的資金費率。如要查詢symbol的資金費率時間間隔，請查詢 可交易產品規格 接口

> 覆蓋範圍: USDT和USDC永續 / 反向永續

時間入参規則

- 只傳 startTime 會報錯
- 只傳 endTime ，則返回endTime往前的200條數據
- 都不傳，返回當前時間的往前200條數據

### HTTP請求 ​

GET /v5/market/funding/history   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| category | true | string | 產品類型. linear , inverse |
| symbol | true | string | 合約名稱 |
| startTime | false | integer | 開始時間戳 (毫秒) |
| endTime | false | integer | 結束時間戳 (毫秒) |
| limit | false | integer | 每頁數量限制. [ 1 , 200 ] . 默認: 200 |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| category | string | 產品類型 |
| list | array | Object |
| > symbol | string | 合約名稱 |
| > fundingRate | string | 資金費率 |
| > fundingRateTimestamp | string | 資金費率時間戳 (毫秒) |

[運行實例 >>](/docs/zh-TW/api-explorer/v5/market/history-fund-rate)
---

### 請求示例 ​

- HTTP
- Python
- GO
- Java
- Node.js

```codeBlockLines_e6Vv
GET /v5/market/funding/history?category=linear&symbol=ETHPERP&limit=1 HTTP/1.1Host: api-testnet.bybit.com
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP()print(session.get_funding_rate_history(    category="linear",    symbol="ETHPERP",    limit=1,))
```

 

```codeBlockLines_e6Vv
import (    "context"    "fmt"    bybit "github.com/bybit-exchange/bybit.go.api")client := bybit.NewBybitHttpClient("", "", bybit.WithBaseURL(bybit.TESTNET))params := map[string]interface{}{"category": "linear", "symbol": "BTCUSDT"}client.NewUtaBybitServiceWithParams(params).GetFundingRateHistory(context.Background())
```

 

```codeBlockLines_e6Vv
import com.bybit.api.client.domain.CategoryType;import com.bybit.api.client.domain.market.*;import com.bybit.api.client.domain.market.request.MarketDataRequest;import com.bybit.api.client.service.BybitApiClientFactory;var client = BybitApiClientFactory.newInstance().newAsyncMarketDataRestClient();var fundingHistoryRequest = MarketDataRequest.builder().category(CategoryType.LINEAR).symbol("BTCUSD).startTime(1632046800000L).endTime(1632133200000L).limit(150).build();client.getFundingHistory(fundingHistoryRequest, System.out::println);
```

 

```codeBlockLines_e6Vv
const { RestClientV5 } = require('bybit-api');const client = new RestClientV5({    testnet: true,});client    .getFundingRateHistory({        category: 'linear',        symbol: 'ETHPERP',        limit: 1,    })    .then((response) => {        console.log(response);    })    .catch((error) => {        console.error(error);    });
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "OK",    "result": {        "category": "linear",        "list": [            {                "symbol": "ETHPERP",                "fundingRate": "0.0001",                "fundingRateTimestamp": "1672041600000"            }        ]    },    "retExtInfo": {},    "time": 1672051897447}
```

 

- HTTP請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例