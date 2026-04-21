[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 交易对杠杆分层标准 (USER_DATA)

## 接口描述 ​

获取交易对的杠杆分层标准

## HTTP请求 ​

GET /dapi/v2/leverageBracket

## 请求权重 ​

1

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| symbol | STRING | NO |  |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

## 响应示例 ​

```codeBlockLines_aHhF
[    {        "symbol": "BTCUSD_PERP",        "notionalCoef": 1.50,   //用户bracket相对默认bracket的倍数，仅在和交易对默认不一样时显示        "brackets": [            {                "bracket": 1,   // 层级                "initialLeverage": 125,  // 该层允许的最高初始杠杆倍数                "qtyCap": 50,  // 该层对应的数量上限                "qtylFloor": 0,  // 该层对应的数量下限                 "maintMarginRatio": 0.004 // 该层对应的维持保证金率				"cum": 0.0  //速算数            },        ]    }]
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例