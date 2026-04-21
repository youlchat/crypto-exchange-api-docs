[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 查询经典统一账户专业版期货负余额收息历史(USER_DATA)

## 接口描述 ​

查询统一账户专业版期货负余额收息历史

## HTTP请求 ​

GET /sapi/v1/portfolio/interest-history

## 请求权重(IP) ​

50

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| asset | STRING | NO |  |
| startTime | LONG | NO | 起始时间 |
| endTime | LONG | NO | 结束时间 |
| size | LONG | NO | 返回的结果集数量 默认值:10 最大值:100 |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

## 响应示例 ​

```codeBlockLines_aHhF
[    {        "asset": "USDT",            "interest": "24.4440",               //利息金额        "interestAccruedTime": 1670227200000,        "interestRate": "0.0001164",         //日利率         "principal": "210000"    } ]
```

 

- 接口描述
- HTTP请求
- 请求权重(IP)
- 请求参数
- 响应示例