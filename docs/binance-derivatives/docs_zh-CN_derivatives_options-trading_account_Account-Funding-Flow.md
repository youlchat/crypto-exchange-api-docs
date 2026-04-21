[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 获取账户资金流水(USER_DATA)

## 接口描述 ​

获取期权账户资金流水

## HTTP请求 ​

GET /eapi/v1/bill

## 请求权重 ​

1

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| currency | STRING | YES | 资产类型目前仅支持USDT |
| recordId | LONG | NO | 返回该 recordId 及之后的成交，缺省返回最近的成交 |
| startTime | LONG | NO | 起始时间如1593511200000 |
| endTime | LONG | NO | 结束时间如1593512200000 |
| limit | INT | NO | 默认100 最大1000 |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

> - 仅支持查询最近3个月的数据

## 响应示例 ​

```codeBlockLines_aHhF
[  {    "id": 1125899906842624000,    "asset": "USDT",              // 资产类型    "amount": "-0.552",           // 数量 (正数为流入，负数为流出)    "type": "FEE",                // 类型 (手续费)    "createDate": 1592449456000,  // 时间  },  {    "id": 1125899906842624000,    "asset": "USDT",              // 资产类型    "amount": "100",              // 数量 (正数为流入，负数为流出)    "type": "CONTRACT",           // 类型(买卖合约)    "createDate": 1592449456000,  // 时间  },  {    "id": 1125899906842624000,    "asset": "USDT",              // 资产类型    "amount": "10000",            // 数量 (正数为流入，负数为流出)    "type": "TRANSFER",           // 类型（资金划转）    "createDate": 1592448410000,  // 时间  }]
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例