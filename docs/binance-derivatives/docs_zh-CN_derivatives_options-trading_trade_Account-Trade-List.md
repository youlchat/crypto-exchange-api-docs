[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 账户成交历史(USER_DATA)

## 接口描述 ​

查询账户成交历史

## HTTP请求 ​

GET /eapi/v1/userTrades

## 请求权重 ​

5

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| symbol | STRING | YES | 交易对 |
| fromId | LONG | NO | 返回该fromId及之后的成交，缺省返回最近的成交 |
| startTime | LONG | NO | 起始时间 |
| endTime | LONG | NO | 结束时间 |
| limit | INT | NO | 返回的结果集数量 默认值:100 最大值:1000. |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

> - 仅支持查询最近3个月的成交记录

## 响应示例 ​

```codeBlockLines_aHhF
[  {    "id": 4611875134427365377,          // id    "tradeId": 239,                     // 交易id    "orderId": 4611875134427365377,     // 订单id    "symbol": "BTC-200730-9000-C",      // 交易对    "price": "100",                     // 成交价    "quantity": "1",                    // 成交量    "fee": "-1.04378629",               // 手续费（负数为扣费）     "realizedProfit": "0.00000000",     // 已实现盈亏    "side": "BUY",                      // 订单方向    "type": "LIMIT",                    // 订单类型     "liquidity": "TAKER",               // TAKER or MAKER          "time": 1592465880683               // 交易时间    "priceScale": 2,                    // 价格精度    "quantityScale": 2,                 // 数量精度     "optionSide": "CALL",               // 期权种类    "quoteAsset": "USDT"                // 报价资产  } ]
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例