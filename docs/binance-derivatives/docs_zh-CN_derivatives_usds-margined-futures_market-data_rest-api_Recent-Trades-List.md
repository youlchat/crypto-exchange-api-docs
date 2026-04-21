[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 近期成交

## 接口描述 ​

获取近期订单簿成交

## HTTP请求 ​

GET /fapi/v1/trades

注意： 响应消息不包含RPI订单，其不可见。

## 请求权重 ​

5

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| symbol | STRING | YES | 交易对 |
| limit | INT | NO | 默认:500，最大1000 |

> - 仅返回订单簿成交，即不会返回保险基金和自动减仓(ADL)成交

## 响应示例 ​

```codeBlockLines_aHhF
[  {    "id": 28457,				// 成交ID    "price": "4.00000100",		// 成交价格    "qty": "12.00000000",		// 成交量    "quoteQty": "48.00",		// 成交额    "time": 1499865549590,		// 时间    "isBuyerMaker": true		// 买方是否为挂单方    "isRPITrade": true		// Maker方是否为RPI挂单  }]
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例