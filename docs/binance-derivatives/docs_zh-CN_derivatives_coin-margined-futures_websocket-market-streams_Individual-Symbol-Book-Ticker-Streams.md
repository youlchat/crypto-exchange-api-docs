[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 按Symbol的最优挂单信息

## 数据流描述 ​

实时推送指定交易对最优挂单信息

## Stream Name ​

<symbol>@bookTicker

## 更新速度 ​

实时

## 响应示例 ​

```codeBlockLines_aHhF
{  "e":"bookTicker",			// 事件类型  "u":17242169,				// 更新ID  "s":"BTCUSD_200626",		// 交易对  "ps":"BTCUSD",				 // 标的交易对  "b":"9548.1",				// 买单最优挂单价格  "B":"52",					// 买单最优挂单数量  "a":"9548.5",				// 卖单最优挂单价格  "A":"11",					// 卖单最优挂单数量  "T":1591268628155,		// 撮合时间  "E":1591268628166			// 事件时间}
```

 

- 数据流描述
- Stream Name
- 更新速度
- 响应示例