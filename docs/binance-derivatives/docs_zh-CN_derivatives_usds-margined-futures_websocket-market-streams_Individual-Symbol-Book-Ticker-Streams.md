[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 按Symbol的最优挂单信息

## 数据流描述 ​

实时推送指定交易对最优挂单信息

## URL PATH ​

/public

## Stream Name ​

<symbol>@bookTicker

注意： 响应消息不包含RPI订单，其不可见。

## 更新速度 ​

实时

## 响应示例 ​

```codeBlockLines_aHhF
{  "e":"bookTicker",		// 事件类型  "u":400900217,     	// 更新ID  "E": 1568014460893,	// 事件推送时间  "T": 1568014460891,	// 撮合时间  "s":"BNBUSDT",     	// 交易对  "b":"25.35190000", 	// 买单最优挂单价格  "B":"31.21000000", 	// 买单最优挂单数量  "a":"25.36520000", 	// 卖单最优挂单价格  "A":"40.66000000"  	// 卖单最优挂单数量}
```

 

- 数据流描述
- URL PATH
- Stream Name
- 更新速度
- 响应示例