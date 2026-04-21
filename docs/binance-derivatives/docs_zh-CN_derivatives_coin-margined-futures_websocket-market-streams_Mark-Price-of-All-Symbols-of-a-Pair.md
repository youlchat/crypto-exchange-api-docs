[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 特定pair最新MarkPrice

## 数据流描述 ​

特定pair最新MarkPrice

## Stream Name ​

<pair>@markPrice 或 <pair>@markPrice@1s

## 更新速度 ​

3000ms 或 1000ms

## 响应示例 ​

```codeBlockLines_aHhF
[   {    "e":"markPriceUpdate",	// 事件类型    "E":1596095725000,		// 事件时间    "s":"BTCUSD_201225",	// 交易对    "p":"10934.62615417",	// 标记价格    "P":"10962.17178236",	// 预估结算价,仅在结算前最后一小时有参考价值	"i":"10933.62615417",   // 指数价格    "r":"",					// 资金费率，对非永续合约显示""    "T":0						// 下个资金时间,对非永续合约显示0  },  {    "e":"markPriceUpdate",    "E":1596095725000,    "s":"BTCUSD_PERP",    "p":"11012.31359011",    "P":"10962.17178236",	"i":"10933.62615417",    "r":"0.00000000",    "T":1596096000000  }]
```

 

- 数据流描述
- Stream Name
- 更新速度
- 响应示例