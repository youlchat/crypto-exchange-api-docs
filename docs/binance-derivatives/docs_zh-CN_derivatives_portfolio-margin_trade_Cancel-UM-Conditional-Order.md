[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 取消UM条件订单(Deprecated)

## 接口描述 ​

取消UM条件订单

## HTTP请求 ​

DELETE /papi/v1/um/conditional/order

## 请求权重 ​

1

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| symbol | STRING | YES |  |
| strategyId | LONG | NO |  |
| newClientStrategyId | STRING | NO |  |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

> - strategyId 与 newClientStrategyId 之一必须发送

## 响应示例 ​

```codeBlockLines_aHhF
{    "newClientStrategyId": "myOrder1",    "strategyId":123445,    "strategyStatus":"CANCELED",    "strategyType": "TRAILING_STOP_MARKET",      "origQty": "11",    "price": "0",    "reduceOnly": false,    "side": "BUY",    "positionSide": "SHORT",    "stopPrice": "9300",                    "symbol": "BTCUSDT",    "timeInForce": "GTC",    "activatePrice": "9020",                "priceRate": "0.3",                    "bookTime": 1566818724710, //条件单下单时间      "updateTime": 1566818724722,    "workingType":"CONTRACT_PRICE",    "priceProtect": false,    "selfTradePreventionMode": "NONE",     "goodTillDate": 0,    "priceMatch": "NONE"   }
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例