[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 当前最优挂单

## 接口描述 ​

返回当前最优的挂单(最高买单，最低卖单)

## HTTP请求 ​

GET /fapi/v1/ticker/bookTicker

注意： 响应消息不包含RPI订单，其不可见。

## 请求权重 ​

单交易对 2 ，无交易对 5

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| symbol | STRING | NO | 交易对 |

> - 不发送交易对参数，则会返回所有交易对信息
> - 该接口返回头中的 X-MBX-USED-WEIGHT-1M 参数不准确，可以忽略

## 响应示例 ​

```codeBlockLines_aHhF
{  "symbol": "BTCUSDT", // 交易对  "bidPrice": "4.00000000", //最优买单价  "bidQty": "431.00000000", //挂单量  "askPrice": "4.00000200", //最优卖单价  "askQty": "9.00000000", //挂单量  "time": 1589437530011   // 撮合引擎时间}
```

 

> 或(当不发送symbol)

```codeBlockLines_aHhF
[	{  		"symbol": "BTCUSDT", // 交易对  		"bidPrice": "4.00000000", //最优买单价  		"bidQty": "431.00000000", //挂单量  		"askPrice": "4.00000200", //最优卖单价  		"askQty": "9.00000000", //挂单量  		"time": 1589437530011   // 撮合引擎时间	}]
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例