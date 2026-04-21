[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 获取UM损益资金流水(USER_DATA)

## 接口描述 ​

获取UM损益资金流水

## HTTP请求 ​

GET /papi/v1/um/income

## 请求权重 ​

30

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| symbol | STRING | NO |  |
| incomeType | STRING | NO | TRANSFER, WELCOME_BONUS, REALIZED_PNL, FUNDING_FEE, COMMISSION, INSURANCE_CLEAR, REFERRAL_KICKBACK, COMMISSION_REBATE, API_REBATE, CONTEST_REWARD, CROSS_COLLATERAL_TRANSFER, OPTIONS_PREMIUM_FEE, OPTIONS_SETTLE_PROFIT, INTERNAL_TRANSFER, AUTO_EXCHANGE, DELIVERED_SETTELMENT, COIN_SWAP_DEPOSIT, COIN_SWAP_WITHDRAW, POSITION_LIMIT_INCREASE_FEE |
| startTime | LONG | NO | 起始时间 |
| endTime | LONG | NO | 结束时间 |
| page | INT | NO | 分页数 |
| limit | INT | NO | 默认 100; 最大 1000 |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

> - 如果 startTime 和 endTime 均未发送, 只会返回最近7天的数据.
> - 如果 incomeType 没有发送，返回所有类型账户损益资金流水。
> - trandId 在相同用户的同一种收益流水类型中是唯一的。
> - 仅保留最近3个月的数据。

## 响应示例 ​

```codeBlockLines_aHhF
[    {        "symbol": "",               // 交易对，仅针对涉及交易对的资金流        "incomeType": "TRANSFER",   // 资金流类型        "income": "-0.37500000",    // 资金流数量，正数代表流入，负数代表流出        "asset": "USDT",            // 资产内容        "info":"TRANSFER",          // 备注信息，取决于流水类型        "time": 1570608000000,              "tranId":9689322392,      // 划转ID        "tradeId":""                // 引起流水产生的原始交易ID     },    {        "symbol": "BTCUSDT",        "incomeType": "COMMISSION",         "income": "-0.01000000",        "asset": "USDT",        "info":"COMMISSION",        "time": 1570636800000,        "tranId":9689322392,        "tradeId":"2059192"    }]
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例