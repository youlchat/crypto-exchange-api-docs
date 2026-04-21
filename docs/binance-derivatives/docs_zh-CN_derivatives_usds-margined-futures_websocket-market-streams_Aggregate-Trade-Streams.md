[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 归集交易

## 数据流描述 ​

同一价格、同一方向、同一时间(100ms计算)的trade会被聚合为一条.

## URL PATH ​

/market

## Stream Name ​

<symbol>@aggTrade

注意： 响应消息字段 q 聚合RPI订单数据，但无任何特殊标签区别。

## 更新速度 ​

100ms

## 响应示例 ​

```codeBlockLines_aHhF
{  "e": "aggTrade",  // 事件类型  "E": 123456789,   // 事件时间  "s": "BNBUSDT",   // 交易对  "a": 5933014,		  // 归集成交 ID  "p": "0.001",     // 成交价格  "q": "100",       // 成交量，包含RPI订单数据  "nq": "100",      // 普通订单成交量，不包含RPI订单数据  "f": 100,         // 被归集的首个交易ID  "l": 105,         // 被归集的末次交易ID  "T": 123456785,   // 成交时间  "m": true         // 买方是否是做市方。如true，则此次成交是一个主动卖出单，否则是一个主动买入单。}
```

 

- 数据流描述
- URL PATH
- Stream Name
- 更新速度
- 响应示例