[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 仓位信息 (USER_DATA)

## 接口描述 ​

获取仓位信息

## HTTP请求 ​

GET /eapi/v1/position

## 请求权重 ​

5

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| symbol | STRING | NO | 交易对如BTC-200730-9000-C |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

## 响应示例 ​

```codeBlockLines_aHhF
[  {    "entryPrice": "1000",             // 开仓均价    "symbol": "BTC-200730-9000-C",    // 交易对    "side": "SHORT",                  // 仓位方向    "quantity": "-0.1",               // 仓位数量    "markValue": "105.00138",         // 期权价值    "unrealizedPNL": "-5.00138",      // 未实现盈亏    "markPrice": "1050.0138",         // 期权标记价格    "strikePrice": "9000",            // 行权价    "expiryDate": 1593511200000,       // 行权时间    "priceScale": 2,                  // 价格精度     "quantityScale": 2,               // 数量精度    "optionSide": "CALL",             // 期权方向    "quoteAsset": "USDT",             // 报价资产    "time": 1762872654561,    "bidQuantity": "0.0000",          // 买单数量    "askQuantity": "0.0000"           // 卖单数量   }]
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例