[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 按Symbol的精简Ticker

## 数据流描述 ​

按Symbol刷新的24小时精简ticker信息.

## Stream Name ​

<symbol>@miniTicker

## 更新速度 ​

500ms

## 响应示例 ​

```codeBlockLines_aHhF
{  "e":"24hrMiniTicker",			// 事件类型  "E":1591267704450,			// 事件时间  "s":"BTCUSD_200626",			// 交易对  "ps":"BTCUSD",				// 标的交易对  "c":"9561.7",					// 最新成交价格  "o":"9580.9",					// 24小时前开始第一笔成交价格  "h":"10000.0",				// 24小时内最高成交价  "l":"7000.0",					// 24小时内最低成交价  "v":"487476",					// 24小时成交量  "q":"33264343847.22378500"	// 24小时成交额(标的数量)}
```

 

- 数据流描述
- Stream Name
- 更新速度
- 响应示例