[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 查看UM当前全部条件挂单 (USER_DATA)

## 接口描述 ​

查看当前全部条件挂单

## HTTP请求 ​

GET /papi/v1/um/algo/openAlgoOrders

## 请求权重 ​

- 带symbol 1
- 不带 40 请小心使用不带symbol参数的调用

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| algoType | STRING | NO |  |
| symbol | STRING | NO |  |
| algoId | LONG | NO |  |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

> - 不带symbol参数，会返回所有交易对的挂单

## 响应示例 ​

```codeBlockLines_aHhF
[   {       "algoId": 2148627,       "clientAlgoId": "MRumok0dkhrP4kCm12AHaB",       "algoType": "CONDITIONAL",       "orderType": "TAKE_PROFIT",       "symbol": "BNBUSDT",       "side": "SELL",       "positionSide": "BOTH",       "timeInForce": "GTC",       "quantity": "0.01",       "algoStatus": "NEW",       "actualOrderId": "",       "actualPrice": "0.00000",       "triggerPrice": "750.000",       "price": "750.000",       "icebergQuantity": null,       "tpTriggerPrice": "0.000",       "tpPrice": "0.000",	   "slTriggerPrice": "0.000",	   "slPrice": "0.000",       "tpOrderType": "",       "selfTradePreventionMode": "EXPIRE_MAKER",       "workingType": "CONTRACT_PRICE",       "priceMatch": "NONE",       "closePosition": false,       "priceProtect": false,       "reduceOnly": false,       "createTime": 1750514941540,       "updateTime": 1750514941540,       "triggerTime": 0,       "goodTillDate": 0   }]
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例