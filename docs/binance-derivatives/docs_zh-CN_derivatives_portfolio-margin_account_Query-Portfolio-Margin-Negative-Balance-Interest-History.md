[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 查询统一账户期货负余额收息历史(USER_DATA)

## 接口描述 ​

查询统一账户期货负余额收息历史

## HTTP请求 ​

GET /papi/v1/portfolio/interest-history

## 请求权重 ​

50

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| asset | STRING | NO |  |
| startTime | LONG | NO |  |
| endTime | LONG | NO |  |
| size | LONG | NO | Default:10 Max:100 |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

> - 响应返回为降序排列。
> - 查询时间范围最大不得超过30天，这是确保数据正确性必须的。
> - 若 startTime 和 endTime 没传，则默认返回最近7天数据。
> - 如果发送了 startTime 且未发送 endTime ，则返回 startTime 到现在的的利息历史记录；若 startTime 至今超过30天，则返回过去30天的利息历史记录。
> - 如果没有发送 startTime 而发送了 endTime ，则返回 endTime 之前7天的利息历史记录。

## 响应示例 ​

```codeBlockLines_aHhF
[    {        "asset": "USDT",            "interest": "24.4440",               //利息金额        "interestAccuredTime": 1670227200000,        "interestRate": "0.0001164",         //日利率         "principal": "210000"    }]
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例