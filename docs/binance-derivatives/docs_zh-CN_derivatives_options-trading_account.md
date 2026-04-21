[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 保证金账户信息

## 接口描述 ​

获取保证金账户信息

## HTTP请求 ​

GET /eapi/v1/marginAccount

## 请求权重 ​

3

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| recvWindow | LONG | NO |  |
| timestamp | LONG | NO |  |

## 响应示例 ​

```codeBlockLines_aHhF
{  "asset": [                      {      "asset": "USDT",                    // 资产      "marginBalance": "10099.448"        // 账户余额      "equity": "10094.44662",                  "available": "8725.92524",                "initialMargin": "1084.52138",            "maintMargin": "151.00138",               "unrealizedPNL": "-5.00138",              "adjustedEquity": "34.13282285"          }  ],   "greek": [    {      "underlying":"BTCUSDT"                    "delta": "-0.05"                          "gamma": "-0.002"                         "theta": "-0.05"                          "vega": "-0.002"                        }  ],  "time": 1592449455993                   // 时间  }{    "asset": [        {            "asset": "USDT",                     // 资产            "marginBalance": "99998.87365244",   // 账户余额            "equity": "99998.87365244",          // 账户权益            "available": "96883.72734374",       // 账户可用            "initialMargin": "3115.14630870",    // 初始保证金            "maintMargin": "0.00000000",         // 维持保证金            "unrealizedPNL": "0.00000000",       // 未实现盈亏            "adjustedEquity": "99998.87365244"   // margin balance + BTC多仓价值        }    ],    "greek": [        {            "underlying": "BTCUSDT",             // 标的资产            "delta": "0",                        // delta            "theta": "0",                        // theta            "gamma": "0",                        // gamma            "vega": "0"                          // vega          }    ],    "time": 1762843368098,    "canTrade": true,    "canDeposit": true,    "canWithdraw": true,    "reduceOnly": false,    "tradeGroupId": -1}  
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例