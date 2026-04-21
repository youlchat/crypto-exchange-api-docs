[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 查询用户负余额自动兑换记录 (USER_DATA)

## 接口描述 ​

查询用户负余额自动兑换记录

## HTTP请求 ​

GET /papi/v1/portfolio/negative-balance-exchange-record

## 请求权重 ​

100

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| startTime | LONG | YES |  |
| endTime | LONG | YES |  |
| recvWindow | LONG | NO | 赋值不能超过 60000 |
| timestamp | LONG | YES |  |

> - 响应返回为降序排列。
> - 查询时间范围最大不得超过3个月。

## 响应示例 ​

```codeBlockLines_aHhF
{  "total": 2,  "rows": [    {      "startTime": 1736263046841,      "endTime": 1736263248179,      "details": [        {          "asset": "ETH",          "negativeBalance": 18,  //当前负余额值          "negativeMaxThreshold": 5  //该资产触发自动兑换的阈值        }      ]    },    {      "startTime": 1736184913252,      "endTime": 1736184965474,      "details": [        {          "asset": "BNB",          "negativeBalance": 1.10264488,          "negativeMaxThreshold": 0        }      ]    }  ]}
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例