[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 全市场强平订单

## 数据流描述 ​

推送全市场强平订单快照信息
每个symbol，1000ms内至多仅推送一条最大的强平订单作为快照

## URL PATH ​

/market

## Stream Name ​

!forceOrder@arr

## 更新速度 ​

实时

## 响应示例 ​

```codeBlockLines_aHhF
{	"e":"forceOrder",                   // 事件类型	"E":1568014460893,                  // 事件时间	"o":{		"s":"BTCUSDT",                   // 交易对		"S":"SELL",                      // 订单方向		"o":"LIMIT",                     // 订单类型		"f":"IOC",                       // 有效方式		"q":"0.014",                     // 订单数量		"p":"9910",                      // 订单价格		"ap":"9910",                     // 平均价格		"X":"FILLED",                    // 订单状态		"l":"0.014",                     // 订单最近成交量		"z":"0.014",                     // 订单累计成交量		"T":1568014460893,          	 // 交易时间	}}
```

 

- 数据流描述
- URL PATH
- Stream Name
- 更新速度
- 响应示例