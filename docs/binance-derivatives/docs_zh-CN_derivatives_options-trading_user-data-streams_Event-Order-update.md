[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 订单/交易 更新推送

## 事件描述 ​

当有新订单创建、订单有新成交或者新的状态变化时会推送此类事件,事件类型统一为 ORDER_TRADE_UPDATE

订单方向

- BUY 买入
- SELL 卖出

订单类型

- LIMIT 限价单

本次事件的具体执行类型

- NEW
- CANCELED 已撤
- EXPIRED 订单失效
- TRADE 交易

订单状态

- NEW
- PARTIALLY_FILLED
- FILLED
- CANCELED
- EXPIRED
- EXPIRED_IN_MATCH

有效方式:

- GTC
- IOC
- FOK
- GTX

强平和ADL:

- 若用户因保证金不足发生强平： c 为"autoclose-XXX"， X 为"NEW"
- 若用户保证金充足但被 ADL: c 为“adl_autoclose”， X 为“NEW”

## URL PATH ​

/private

## 事件类型 ​

ORDER_TRADE_UPDATE

## 更新速度 ​

50ms

## 响应示例 ​

```codeBlockLines_aHhF
{  "e":"ORDER_TRADE_UPDATE",             // 事件类型  "E":1568879465651,                    // 事件时间  "T":1568879465650,                    // 交易时间  "o":{                                    "s":"BTCUSDT",                      // 交易对    "c":"TEST",                         // 客户端自定订单ID      // 特殊的自定义订单ID:      // "autoclose-"开头的字符串: 系统强平订单      // "adl_autoclose": ADL自动减仓订单    "S":"SELL",                          // 方向    "o":"TRAILING_STOP_MARKET",          // 订单类型    "f":"GTC",                           // 有效方式    "q":"0.001",                         // 订单原始数量    "p":"0",                             // 订单原始价格    "ap":"0",                            // 订单平均价格    "x":"NEW",                           // 本次事件的具体执行类型    "X":"NEW",                           // 订单的当前状态    "i":8886774,                         // 订单ID    "l":"0",                             // 订单末次成交量    "z":"0",                             // 订单累计已成交量    "L":"0",                             // 订单末次成交价格    "N":"USDT",                          // 手续费资产    "n":"0",                             // 手续费，负数代表手续费收取    "T":1568879465650,                   // 交易时间    "t":0,                               // 交易id    "b":"0",                             // 买单总数量    "a":"9.91",                          // 卖单总数量    "m":false,                           // 该成交是作为挂单成交    "R":false,                           // 是否是只减仓单    "ot":"TRAILING_STOP_MARKET",         // 原始订单类型    "rp":"0",                            // 该交易实现盈亏    "V":"EXPIRE_TAKER"                   // 自成交防止模式  }}
```

 

- 事件描述
- URL PATH
- 事件类型
- 更新速度
- 响应示例