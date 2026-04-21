[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 最新标记价格

## 数据流描述 ​

最新标记价格

## URL PATH ​

/market

## Stream Name ​

<symbol>@markPrice 或 <symbol>@markPrice@1s

## 更新速度 ​

3000ms 或 1000ms

## 响应示例 ​

```codeBlockLines_aHhF
{    "e": "markPriceUpdate",  	// 事件类型    "E": 1562305380000,      	// 事件时间    "s": "BTCUSDT",          	// 交易对    "p": "11794.15000000",   	// 标记价格    "ap": "11794.15000000",   // 标记价格移动平均    "i": "11784.62659091",		// 现货指数价格    "P": "11784.25641265",		// 预估结算价,仅在结算前最后一小时有参考价值    "r": "0.00038167",       	// 资金费率    "T": 1562306400000       	// 下次资金时间  }
```

 

- 数据流描述
- URL PATH
- Stream Name
- 更新速度
- 响应示例