[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 全市场的精简Ticker

## 数据流描述 ​

所有symbol24小时精简ticker信息.需要注意的是，只有发生变化的ticker更新才会被推送。

## URL PATH ​

/market

## Stream Name ​

!miniTicker@arr

## 更新速度 ​

1000ms

## 响应示例 ​

```codeBlockLines_aHhF
[    {    "e": "24hrMiniTicker",  // 事件类型    "E": 123456789,         // 事件时间(毫秒)    "s": "BNBUSDT",          // 交易对    "c": "0.0025",          // 最新成交价格    "o": "0.0010",          // 24小时前开始第一笔成交价格    "h": "0.0025",          // 24小时内最高成交价    "l": "0.0010",          // 24小时内最低成交价    "v": "10000",           // 成交量    "q": "18"               // 成交额  }]
```

 

- 数据流描述
- URL PATH
- Stream Name
- 更新速度
- 响应示例