[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 获取杠杆利息历史(USER_DATA)

## 接口描述 ​

获取杠杆利息历史

## HTTP请求 ​

GET /papi/v1/margin/marginInterestHistory

## 请求权重 ​

1

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| asset | STRING | NO |  |
| startTime | LONG | NO |  |
| endTime | LONG | NO |  |
| current | LONG | NO | 当前查询页。 开始值 1. 默认:1 |
| size | LONG | NO | 默认:10 最大:100 |
| archived | STRING | NO | 默认: false . 查询6个月以前的数据，需要设为 true |
| recvWindow | LONG | NO | 赋值不能超过 60000 |
| timestamp | LONG | YES |  |

> - 响应返回为降序排列。
> - 查询时间范围最大不得超过30天，这是确保数据正确性必须的。
> - 若 startTime 和 endTime 没传，则默认返回最近7天数据。
> - 如果发送了 startTime 且未发送 endTime ，则返回 startTime 到现在的的利息历史记录；若 startTime 至今超过30天，则返回过去30天的利息历史记录。
> - 如果没有发送 startTime 而发送了 endTime ，则返回 endTime 之前7天的利息历史记录。
> - 返回的type数据有5种类型: PERIODIC 每小时收的利息 ON_BORROW 借款的时候第一次收的利息 PERIODIC_CONVERTED 每小时收的利息，用BNB抵扣 ON_BORROW_CONVERTED 借款的时候第一次收的利息，用BNB抵扣 PORTFOLIO 统一账户负余额每日利息

## 响应示例 ​

```codeBlockLines_aHhF
{  "rows": [    {                  "txId": 1352286576452864727,                 "interestAccuredTime": 1672160400000,                  "asset": "USDT",       "rawAsset": “USDT”,                 "principal": "45.3313",                  "interest": "0.00024995",                  "interestRate": "0.00013233",                  "type": "ON_BORROW"              }  ],  "total": 1}
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例