[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 近期成交

## 接口描述 ​

获取近期订单簿成交

## HTTP请求 ​

GET /eapi/v1/trades

## 请求权重 ​

5

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| symbol | STRING | YES | 交易对 |
| limit | INT | NO | 默认:100，最大500 |

## 响应示例 ​

```codeBlockLines_aHhF
[    {        "id": 2323857420768529130,        "tradeId": 1,                    // TradeId        "symbol": "BTC-251123-126000-C", // 交易对        "price": "1300",                 // 成交价格        "qty": "0.1",                    // 成交量        "quoteQty": "130",               // 成交额        "side": -1,                      // 主动成交方方向（-1 Sell，1 Buy）        "time": 1762780453623            // 时间     }]
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例