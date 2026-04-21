[跳至主要内容](#)

本頁導覽

衍生性商品交易訂單價格限制，請參考 公告  現貨交易訂單價格限制，請參考 公告

### HTTP請求 ​

GET /v5/market/price-limit   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| category | false | string | 產品類型. spot , linear , inverse 當 category 不指定時, 默認是 linear |
| symbol | true | string | 合約名稱 |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| symbol | string | 合約名稱 |
| buyLmt | string | 最高買價 |
| sellLmt | string | 最低賣價 |
| ts | string | 時間戳（以毫秒為單位） |

### 請求示例 ​

- HTTP
- Python
- Go
- Java
- Node.js

```codeBlockLines_e6Vv
GET /v5/market/price-limit?category=linear&symbol=BTCUSDT HTTP/1.1Host: api-testnet.bybit.com
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(    testnet=True,)print(session.get_price_limit(    category="linear",    symbol="BTCUSDT",))
```

 

```codeBlockLines_e6Vv

```

 

```codeBlockLines_e6Vv

```

 

```codeBlockLines_e6Vv

```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "",    "result": {        "symbol": "BTCUSDT",        "buyLmt": "105878.10",        "sellLmt": "103781.60",        "ts": "1750302284491"    },    "retExtInfo": {},    "time": 1750302285376}
```

 

- HTTP請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例