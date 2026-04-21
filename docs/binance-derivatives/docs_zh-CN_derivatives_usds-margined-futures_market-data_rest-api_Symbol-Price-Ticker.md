[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 最新价格

## 接口描述 ​

返回最近价格

## HTTP请求 ​

GET /fapi/v1/ticker/price

## 请求权重 ​

单交易对 1 ，无交易对 2

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| symbol | STRING | NO | 交易对 |

> - 不发送交易对参数，则会返回所有交易对信息

## 响应示例 ​

> 响应:

```codeBlockLines_aHhF
{  "symbol": "LTCBTC",		// 交易对  "price": "4.00000200",		// 价格  "time": 1589437530011   // 撮合引擎时间}
```

 

> 或(当不发送symbol)

```codeBlockLines_aHhF
[	{  		"symbol": "BTCUSDT",	// 交易对  		"price": "6000.01",		// 价格  		"time": 1589437530011   // 撮合引擎时间	}]
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例