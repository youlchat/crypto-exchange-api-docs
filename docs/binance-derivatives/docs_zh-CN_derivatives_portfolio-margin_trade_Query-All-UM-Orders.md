[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 查询所有UM订单(包括历史订单)(USER_DATA)

## API Description ​

查询所有UM订单

## HTTP请求 ​

GET /papi/v1/um/allOrders

## 请求权重 ​

5

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| symbol | STRING | YES |  |
| orderId | LONG | NO |  |
| startTime | LONG | NO |  |
| endTime | LONG | NO |  |
| limit | INT | NO | Default 500; max 1000. |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

> - orderId 或 origClientOrderId 必须至少发送一个
> - 请注意，如果订单满足如下条件，不会被查询到： 订单的最终状态为 CANCELED 或 EXPIRED ，并且 订单没有任何的成交记录，并且 订单生成时间 + 3天 < 当前时间
> - 查询时间范围最大不得超过7天
> - 默认查询最近7天内的数据

## 响应示例 ​

```codeBlockLines_aHhF
[  {    "avgPrice": "0.00000",    "clientOrderId": "abc",    "cumQuote": "0",    "executedQty": "0",    "orderId": 1917641,    "origQty": "0.40",    "origType": "LIMIT",    "price": "0",    "reduceOnly": false,    "side": "BUY",    "positionSide": "SHORT",    "status": "NEW",    "symbol": "BTCUSDT",    "time": 1579276756075,                  "timeInForce": "GTC",    "type": "LIMIT",    "updateTime": 1579276756075，    "selfTradePreventionMode": "NONE",     "goodTillDate": 0,    "priceMatch": "NONE"           }]
```

 

- API Description
- HTTP请求
- 请求权重
- 请求参数
- 响应示例