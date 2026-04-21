[跳至主要内容](#)

本頁導覽

訂閱Bybit平台上最近成交的推送.  從用戶訂閱開始, 實時推送增量交易歷史, 有成交數據就推送.

推送頻率: 實時

Topic:  publicTrade.{symbol} 注意 : 期權使用baseCoin, e.g., publicTrade.BTC

備註

- 對於期貨和現貨, 單條消息至多含有1024個成交, 一個撮合包如果超過1024個成交, 則會拆成多條消息下發
- 對於盤前合約, 直到 ContinuousTrading (連續競價)階段, publicTrade數據才會下發

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| id | string | 消息 id. 期權沒有該字段 |
| topic | string | Topic名 |
| type | string | 數據類型. snapshot |
| ts | number | 行情服務生成數據的時間戳 (毫秒) |
| data | array | Object. 如有多條, 則數組中的元素按照匹配時間升序排序 |
| > T | number | 成交時間戳 (毫秒) |
| > s | array | 合約名稱 |
| > S | string | 吃單方向. Buy , Sell |
| > v | string | 成交數量 |
| > p | string | 成交價格 |
| > L | string | 價格變化的方向. 期權沒有該字段 |
| > i | string | 成交Id |
| > BT | boolean | 成交類型是否為大宗交易 |
| > RPI | boolean | 成交類型是否為RPI交易 |
| > seq | integer | 撮合序列號 |
| > mP | string | 標記價格, 期權的特有字段 |
| > iP | string | 指數價格, 期權的特有字段 |
| > mIv | string | 標記iv, 期權的特有字段 |
| > iv | string | iv, 期權的特有字段 |

### 訂閱示例 ​

```codeBlockLines_e6Vv
from pybit.unified_trading import WebSocketfrom time import sleepws = WebSocket(    testnet=True,    channel_type="linear",)def handle_message(message):    print(message)ws.trade_stream(    symbol="BTCUSDT",    callback=handle_message)while True:    sleep(1)
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "topic": "publicTrade.BTCUSDT",    "type": "snapshot",    "ts": 1672304486868,    "data": [        {            "T": 1672304486865,            "s": "BTCUSDT",            "S": "Buy",            "v": "0.001",            "p": "16578.50",            "L": "PlusTick",            "i": "20f43950-d8dd-5b31-9112-a178eb6023af",            "BT": false,            "seq": 1783284617        }    ]}
```

 

- 響應參數
- 訂閱示例
- 響應示例