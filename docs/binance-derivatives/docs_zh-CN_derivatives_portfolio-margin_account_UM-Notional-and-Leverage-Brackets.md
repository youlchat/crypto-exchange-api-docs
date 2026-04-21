[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 查询UM杠杆分层标准 (USER_DATA)

## 接口描述 ​

查询UM杠杆分层标准

## HTTP请求 ​

GET /papi/v1/um/leverageBracket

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
[    {        "symbol": "ETHUSDT",        "notionalCoef": "4.0",        "brackets": [            {                "bracket": 1,   // 层级                "initialLeverage": 75,  // 该层允许的最高初始杠杆倍数                "notionalCap": 10000,  // 该层对应的数量上限                "notionalFloor": 0,  // 该层对应的数量下限                 "maintMarginRatio": 0.0065, // 该层对应的维持保证金率                "cum":0 // 速算数            },        ]    }]
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例