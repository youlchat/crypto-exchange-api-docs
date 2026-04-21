[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 杠杆分层标准 (USER_DATA)

## 接口描述 ​

查询账户特定交易对的杠杆分层标准

## HTTP请求 ​

GET /fapi/v1/leverageBracket

## 请求权重 ​

1

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| symbol | STRING | NO |  |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

## 响应示例 ​

> 响应:

```codeBlockLines_aHhF
[    {        "symbol": "ETHUSDT",	    "notionalCoef": 1.50,   //用户bracket相对默认bracket的倍数，仅在和交易对默认不一样时显示        "brackets": [            {                "bracket": 1,   // 层级                "initialLeverage": 75,  // 该层允许的最高初始杠杆倍数                "notionalCap": 10000,  // 该层对应的名义价值上限                "notionalFloor": 0,  // 该层对应的名义价值下限                 "maintMarginRatio": 0.0065, // 该层对应的维持保证金率                "cum": 0.0 // 速算数            },        ]    }]
```

 

> 或 (若发送symbol)

```codeBlockLines_aHhF
{    "symbol": "ETHUSDT",    "notionalCoef": 1.50,    "brackets": [        {            "bracket": 1,            "initialLeverage": 75,            "notionalCap": 10000,            "notionalFloor": 0,            "maintMarginRatio": 0.0065,            "cum":0        },    ]}
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例