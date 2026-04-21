[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 当前最优挂单

## 接口描述 ​

返回当前最优的挂单(最高买单,最低卖单)

## HTTP请求 ​

GET /dapi/v1/ticker/bookTicker

## 请求权重 ​

单交易对 2 ，无交易对 5

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| symbol | STRING | NO | 交易对 |
| pair | STRING | NO | 标的交易对 |

> - symbol 和 pair 不接受同时发送
> - 发送 pair的,返回pair对应所有正在交易的symbol数据
> - symbol,pair 都没有发送的,返回所有symbol数据

## 响应示例 ​

```codeBlockLines_aHhF
[	{		"lastUpdateId": 1027024,  		"symbol": "BTCUSD_200626",	// 交易对  		"pair": "BTCUSD",			// 标的交易对  		"bidPrice": "9650.1",		//最优买单价  		"bidQty": "16",				//最优买单挂单量  		"askPrice": "9650.3",		//最优卖单价  		"askQty": "7",				//最优卖单挂单量  		"time": 1591257300345	}]
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例