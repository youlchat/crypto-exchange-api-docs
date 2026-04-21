[跳至主要内容](#)

本頁導覽

查詢標記價格K線

> 覆蓋範圍: USDT永續 / USDT交割 / USDC永續 / USDC交割 / 反向合約 / 期權

### HTTP請求 ​

GET /v5/market/mark-price-kline   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| category | false | string | 產品類型. linear , inverse , option 當 category 不指定時, 默認是 linear |
| symbol | true | string | 合約名稱 |
| interval | true | string | 時間粒度. 1 , 3 , 5 , 15 , 30 , 60 , 120 , 240 , 360 , 720 , D , M , W |
| start | false | integer | 開始時間戳 (毫秒) |
| end | false | integer | 結束時間戳 (毫秒) |
| limit | false | integer | 每頁數量限制. 合約: [ 1 , 1000 ] , 期權: [ 1 , 500 ] . 默認: 200 |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| category | string | 產品類型 |
| symbol | string | 合約名稱 |
| list | array | 一個字符串數組構成單個蠟燭 按照 startTime 降序排列 |
| > list [0] : startTime | string | 蠟燭的開始時間戳 (毫秒) |
| > list [1] : openPrice | string | 開始價格 |
| > list [2] : highPrice | string | 最高價格 |
| > list [3] : lowPrice | string | 最低價格 |
| > list [4] : closePrice | string | 結束價格. 如果蠟燭尚未結束，則表示為最新成交價格 |

[運行實例 >>](/docs/zh-TW/api-explorer/v5/market/mark-kline)
---

### 請求示例 ​

- HTTP
- Python
- Go
- Java
- Node.js

```codeBlockLines_e6Vv
GET /v5/market/mark-price-kline?category=linear&symbol=BTCUSDT&interval=15&start=1670601600000&end=1670608800000&limit=1 HTTP/1.1Host: api-testnet.bybit.com
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(testnet=True)print(session.get_mark_price_kline(    category="linear",    symbol="BTCUSDT",    interval=15,    start=1670601600000,    end=1670608800000,    limit=1,))
```

 

```codeBlockLines_e6Vv
import (    "context"    "fmt"    bybit "github.com/bybit-exchange/bybit.go.api")client := bybit.NewBybitHttpClient("", "", bybit.WithBaseURL(bybit.TESTNET))params := map[string]interface{}{"category": "spot", "symbol": "BTCUSDT", "interval": "1"}client.NewUtaBybitServiceWithParams(params).GetMarkPriceKline(context.Background())
```

 

```codeBlockLines_e6Vv
import com.bybit.api.client.domain.CategoryType;import com.bybit.api.client.domain.market.*;import com.bybit.api.client.domain.market.request.MarketDataRequest;import com.bybit.api.client.service.BybitApiClientFactory;var client = BybitApiClientFactory.newInstance().newAsyncMarketDataRestClient();var marketKLineRequest = MarketDataRequest.builder().category(CategoryType.LINEAR).symbol("BTCUSDT").marketInterval(MarketInterval.WEEKLY).build();client.getMarketPriceLinesData(marketKLineRequest, System.out::println);
```

 

```codeBlockLines_e6Vv
const { RestClientV5 } = require('bybit-api');const client = new RestClientV5({    testnet: true,});client    .getMarkPriceKline({        category: 'linear',        symbol: 'BTCUSD',        interval: '15',        start: 1670601600000,        end: 1670608800000,        limit: 1,    })    .then((response) => {        console.log(response);    })    .catch((error) => {        console.error(error);    });
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "OK",    "result": {        "symbol": "BTCUSDT",        "category": "linear",        "list": [            [            "1670608800000",            "17164.16",            "17164.16",            "17121.5",            "17131.64"            ]        ]    },    "retExtInfo": {},    "time": 1672026361839}
```

 

- HTTP請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例