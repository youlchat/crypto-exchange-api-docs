[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 查询历史成交 (MARKET_DATA)

## 接口描述 ​

查询订单簿历史成交

## HTTP请求 ​

GET /dapi/v1/historicalTrades

## 请求权重 ​

20

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| symbol | STRING | YES | 交易对 |
| limit | INT | NO | 默认值:100 最大值:500. |
| fromId | LONG | NO | 从哪一条成交id开始返回. 缺省返回最近的成交记录 |

> - 仅返回订单簿成交，即不会返回保险基金和自动减仓(ADL)成交
> - 仅支持返回最近1个月的数据

## 响应示例 ​

```codeBlockLines_aHhF
[  {    "id": 595103,				// 成交ID    "price": "9642.2",			// 成交价格    "qty": "1",					// 成交量(张数)    "baseQty": "0.01037108",	// 成交额(标的物数量)    "time": 1499865549590,		// 时间    "isBuyerMaker": true		// 买方是否为挂单方  }]
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例