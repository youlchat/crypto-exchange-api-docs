[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 查询杠杆账户挂单记录(USER_DATA)

## 接口描述 ​

查询杠杆账户挂单记录

## HTTP请求 ​

GET /papi/v1/margin/openOrders

## 请求权重 ​

5

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| symbol | STRING | YES |  |
| recvWindow | LONG | NO | 赋值不能大于 60000 |
| timestamp | LONG | YES |  |

注意:

- 如未发送 symbol ，返回所有 symbols 订单记录。
- 当返回所有symbols时，针对限速器计数的请求数量等于当前在交易所交易的symbols数量。

## 响应示例 ​

```codeBlockLines_aHhF
[   {       "clientOrderId": "qhcZw71gAkCCTv0t0k8LUK",       "cummulativeQuoteQty": "0.00000000",       "executedQty": "0.00000000",       "icebergQty": "0.00000000",       "isWorking": true,       "orderId": 211842552,       "origQty": "0.30000000",       "price": "0.00475010",       "side": "SELL",       "status": "NEW",       "stopPrice": "0.00000000",       "symbol": "BNBBTC",       "time": 1562040170089,       "timeInForce": "GTC",       "type": "LIMIT",       "updateTime": 1562040170089，       "accountId": 152950866,       "selfTradePreventionMode": "EXPIRE_TAKER",       "preventedMatchId": null,       "preventedQuantity": null    }]
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例