[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 查询历史订单(USER_DATA)

## 接口描述 ​

查询5天内的历史订单，订单的最终状态为 CANCELED 或者 FILLED 或者 REJECTED

## HTTP请求 ​

GET /eapi/v1/historyOrders

## 请求权重 ​

3

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| symbol | STRING | YES | 交易对 |
| orderId | LONG | NO | 只返回此orderID及之后的订单，缺省返回最近的订单 |
| startTime | LONG | NO | 起始时间 |
| endTime | LONG | NO | 结束时间 |
| limit | INT | NO | 返回的结果集数量 默认值:500 最大值:1000 |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

## 响应示例 ​

```codeBlockLines_aHhF
[  {    "orderId": 4611875134427365377,     // 订单Id    "symbol": "BTC-200730-9000-C",      // 交易对    "price": "100",                     // 订单价格    "quantity": "1",                    // 订单数量    "executedQty": "0",                 // 已经成交的交易量    "side": "BUY",                      // 订单方向    "type": "LIMIT",                    // 订单类型    "timeInForce": "GTC",               // 有效时间    "reduceOnly": false,                // 仅减仓    "createTime": 1592465880683,        // 订单创建时间    "updateTime": 1592465880683,        // 订单更新时间    "status": "ACCEPTED",               // 订单状态    "avgPrice": "0",                    // 已成交平均价    "clientOrderId": "",                // 用户自定义订单id           "priceScale": 2,                    // 价格精度      "quantityScale": 2,                 // 数量精度    "optionSide": "CALL",               // 期权类型    "quoteAsset": "USDT",               // 报价资产    "mmp": false                        // 是否为MMP订单  }]
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例