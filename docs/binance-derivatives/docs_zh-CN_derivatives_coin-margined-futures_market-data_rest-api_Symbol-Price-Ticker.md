[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 最新价格

## 接口描述 ​

返回最近价格

## HTTP请求 ​

GET /dapi/v1/ticker/price

## 请求权重 ​

- 单交易对 1 ，不传交易对 2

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
[	{  		"symbol": "BTCUSD_200626",	// 交易对  		"ps": "BTCUSD",  			// 标的交易对  		"price": "9647.8",			// 价格  		"time": 1591257246176  		// 时间	}]
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例