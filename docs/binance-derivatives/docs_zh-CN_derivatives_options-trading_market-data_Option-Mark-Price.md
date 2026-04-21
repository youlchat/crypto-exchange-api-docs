[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 查询期权标记价格

## 接口描述 ​

查询期权标记价格

## HTTP请求 ​

GET /eapi/v1/mark

## 请求权重 ​

5

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| symbol | STRING | NO | 交易对 |

## 响应示例 ​

```codeBlockLines_aHhF
[  {    "symbol": "BTC-200730-9000-C",// 交易对    "markPrice": "1343.2883",     // 标记价格    "bidIV": "1.40000077",        // 买一隐含波动率    "askIV": "1.50000153",        // 卖一隐含波动率    "markIV": "1.45000000"        // 标记价格隐含波动率    "delta": "0.55937056",        // delta    "theta": "3739.82509871",     // theta    "gamma": "0.00010969",        // gamma    "vega": "978.58874732",       // vega    "highPriceLimit": "1618.241", // 买最高限价    "lowPriceLimit": "1068.3356"  // 卖最低限价    "riskFreeInterest": "0.1"     // 无风险利率  }]
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例