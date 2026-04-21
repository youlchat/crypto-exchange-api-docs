[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 撤销订单(TRADE)

## 接口描述 ​

撤销订单。

## HTTP请求 ​

DELETE /eapi/v1/order

## 请求权重 ​

1

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| symbol | STRING | YES | 交易对 |
| orderId | LONG | NO | 系统订单号 |
| clientOrderId | STRING | NO | 用户自定义的订单号 |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

> - orderId 与 origClientOrderId 必须至少发送一个

## 响应示例 ​

```codeBlockLines_aHhF
{  "orderId": 4611875134427365377,     // System order number  "symbol": "BTC-200730-9000-C",      // Option trading pair  "price": "100",                     // Order Price  "quantity": "1",                    // Order Quantity  "executedQty": "0",                 // Number of executed quantity  "side": "BUY",                      // Buy/sell direction  "type": "LIMIT",                    // Order type  "timeInForce": "GTC",               // Time in force method  "reduceOnly": false,                // Order is reduce only Y/N  "createDate": 1592465880683,        // Order Time  "updateTime": 1566818724722,        // Update time   "status": "ACCEPTED",               // Order status  "avgPrice": "0",                    // Average price of completed trade  "source": "API",  "clientOrderId": "",                // Client order ID  "priceScale": 4,  "quantityScale": 4,  "optionSide": "CALL",  "quoteAsset": "USDT",  "mmp": false,  "selfTradePreventionMode": "EXPIRE_MAKER"   // 订单自成交保护模式}
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例