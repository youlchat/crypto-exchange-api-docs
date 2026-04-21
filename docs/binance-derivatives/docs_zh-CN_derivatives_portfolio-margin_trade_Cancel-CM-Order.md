[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 撤销CM订单(TRADE)

## 接口描述 ​

撤销CM订单

## HTTP请求 ​

DELETE /papi/v1/cm/order

## 请求权重 ​

1

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| symbol | STRING | YES |  |
| orderId | LONG | NO |  |
| origClientOrderId | STRING | NO |  |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

> - orderId 或 origClientOrderId 必须至少发送一个

## 响应示例 ​

```codeBlockLines_aHhF
{    "avgPrice": "0.0",    "clientOrderId": "myOrder1",    "cumQty": "0",    "cumBase": "0",    "executedQty": "0",    "orderId": 283194212,    "origQty": "2",    "price": "0",    "reduceOnly": false,    "side": "BUY",    "positionSide": "SHORT",      "status": "CANCELED",              "symbol": "BTCUSD_200925",    "pair": "BTCUSD",    "timeInForce": "GTC",    "type": "LIMIT",    "updateTime": 1571110484038,}
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例