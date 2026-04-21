[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 查询单个订单(TRADE)

## 接口描述 ​

查询订单状态。

- 以下订单无法找到: 订单状态为 CANCELED or REJECTED ， AND 订单没有成交记录， AND 订单生成时间 + 3天 < 当前时间

## HTTP请求 ​

GET /eapi/v1/order

## 请求权重 ​

1

## 请求参数 ​

参数:

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| symbol | STRING | YES | 交易对如：BTC-200730-9000-C |
| orderId | LONG | NO | 订单id |
| clientOrderId | STRING | NO | 用户自定义的订单号 |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

> - 至少需要发送 orderId 或 clientOrderId

## 响应示例 ​

> 响应:

```codeBlockLines_aHhF
{  "orderId": 4611875134427365377,     // 订单号  "symbol": "BTC-200730-9000-C",      // 交易对  "price": "100",                     // 订单价格  "quantity": "1",                    // 订单数量  "executedQty": "0",                 // 执行数量  "side": "BUY",                      // 订单方向  "type": "LIMIT",                    // 订单类型  "timeInForce": "GTC",               // 有效时间  "reduceOnly": false,                // 仅减仓  "postOnly": false,                  // 仅做maker  "createTime": 1592465880683,        // 下单时间  "updateTime": 1566818724722,        // 更新时间  "status": "NEW",                    // 订单状态  "avgPrice": "0",                    // 成交均价  "clientOrderId": ""                 // 自定义id  "priceScale": 2,  "quantityScale": 2,  "optionSide": "CALL",  "quoteAsset": "USDT",  "mmp": false,  "selfTradePreventionMode": "EXPIRE_MAKER"   // 订单自成交保护模式}
```

 

> 无订单响应:

```codeBlockLines_aHhF
{    "code": -2013,    "msg": "Order does not exist"}
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例