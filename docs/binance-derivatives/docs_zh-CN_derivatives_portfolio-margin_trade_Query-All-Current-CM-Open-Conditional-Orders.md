[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 查看CM当前全部条件挂单(USER_DATA)

## 接口描述 ​

查看CM当前全部条件挂单。 请小心使用不带symbol参数的调用

## HTTP请求 ​

GET /papi/v1/cm/conditional/openOrders

## 请求权重 ​

带symbol 1 ;  不带 40

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| symbol | STRING | NO |  |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

> - 不带symbol参数，会返回所有交易对的条件挂单

## 响应示例 ​

```codeBlockLines_aHhF
[  {    "newClientStrategyId": "abc",     "strategyId":123445,    "strategyStatus":"NEW",    "strategyType": "TRAILING_STOP_MARKET",        "origQty": "0.40",    "price": "0",    "reduceOnly": false,    "side": "BUY",    "positionSide": "SHORT",    "stopPrice": "9300",                    "symbol": "BTCUSD",     "bookTime": 1566818724710,                  "updateTime": 1566818724722,  //条件单下单时间      "timeInForce": "GTC",    "activatePrice": "9020",               "priceRate": "0.3"                 }]
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例