[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 用户强平单历史(USER_DATA)

## 接口描述 ​

查询用户UM强平单历史

## HTTP请求 ​

GET /papi/v1/um/forceOrders

## 请求权重 ​

带symbol 20 , 不带symbol 50

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| symbol | STRING | NO |  |
| autoCloseType | ENUM | NO | LIQUIDATION : 强平单, ADL : ADL 减仓单. |
| startTime | LONG | NO |  |
| endTime | LONG | NO |  |
| limit | INT | NO | 默认 50；最大 100. |
| recvWindow | LONG | NO | 赋值不能超过 60000 |
| timestamp | LONG | YES |  |

> - 如果没有传 autoCloseType ，强平单和 ADL 减仓单都会被返回
> - 如果没有传 startTime , 只会返回 endTime 之前 7 天内的数据
> - 本接口仅支持最近90天数据的查询

## 响应示例 ​

```codeBlockLines_aHhF
[  {    orderId: 6071832819,    symbol: "BTCUSDT",    status: "FILLED",    clientOrderId: "autoclose-1596107620040000020",    price: "10871.09",    avgPrice: "10913.21000",    origQty: "0.001",    executedQty: "0.001",    cumQuote: "10.91321",    timeInForce: "IOC",    type: "LIMIT",    reduceOnly: false,    side: "SELL",    positionSide: "BOTH",    origType: "LIMIT",    time: 1596107620044,    updateTime: 1596107620087,  },]
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例