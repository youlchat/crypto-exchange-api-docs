[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 综合指数交易对信息流

## 数据流描述 ​

获取交易对为综合指数的基础成分信息。
推送间隔1000毫秒(如有刷新)

## URL PATH ​

/market

## Stream Name ​

<symbol>@compositeIndex

## 更新速度 ​

1000ms

## 响应示例 ​

```codeBlockLines_aHhF
{  "e":"compositeIndex",		// 事件类型  "E":1602310596000,		// 事件事件  "s":"DEFIUSDT",			// 交易对  "p":"554.41604065",		// 价格  "C":"baseAsset",  "c":[					// 成分信息  	{  		"b":"BAL",			// 基础资产  		"q":"USDT",         // 报价资产  		"w":"1.04884844",	// 权重(数量)  		"W":"0.01457800",   // 权重(比例)  		"i":"24.33521021"   // 指数价格  	},  	{  		"b":"BAND",  		"q":"USDT",          		"w":"3.53782729",  		"W":"0.03935200",  		"i":"7.26420084"    }  ]}
```

 

- 数据流描述
- URL PATH
- Stream Name
- 更新速度
- 响应示例