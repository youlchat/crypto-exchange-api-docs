[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 查询经典统一账户专业版穿仓借贷偿还历史(USER_DATA)

## 接口描述 ​

查询统一账户专业版穿仓借贷偿还历史

## HTTP请求 ​

GET /sapi/v1/portfolio/pmloan-history

## 请求权重(IP) ​

500

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| startTime | LONG | NO | 起始时间 |
| endTime | LONG | NO | 结束时间 |
| size | LONG | NO | 返回的结果集数量 默认值:10 最大值:100 |
| current | LONG | NO | 默认值：1 |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

- startTime 和 endTime 间隔不能超过 360天
- 如果 startTime 和 endTime 没有传, 默认返回最近30天的记录
- 如果传了 startTime 但没有传 endTime , 返回记录 [startTime, startTime+30d].
- 如果没传 startTime 但传了 endTime , 返回记录[endTime-30d, endTime].

## 响应示例 ​

```codeBlockLines_aHhF
{  "total": 3,  "rows": [    {      "asset": "USDT",      "amount": "404.80294503",      "repayTime": 1731336427804    },    {      "asset": "USDT",      "amount": "4620.41204574",      "repayTime": 1726125090016    }  ]}
```

 

- 接口描述
- HTTP请求
- 请求权重(IP)
- 请求参数
- 响应示例