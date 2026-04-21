[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 查询账户信息(USER_DATA)

## 接口描述 ​

查询账户信息

## HTTP请求 ​

GET /papi/v1/account

## 请求权重 ​

20

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

## 响应示例 ​

```codeBlockLines_aHhF
{   "uniMMR": "5167.92171923",   // 统一账户维持保证金率   "accountEquity": "73.47428058",   // 以USD计价的账户权益   "actualEquity": "122607.35137903",   // 不考虑质押率的以USD计价账户权益   "accountInitialMargin": "23.72469206",    "accountMaintMargin": "23.72469206", // 以USD计价统一账户维持保证金   "accountStatus": "NORMAL"   // 统一账户账户状态："NORMAL", "MARGIN_CALL", "SUPPLY_MARGIN", "REDUCE_ONLY", "ACTIVE_LIQUIDATION", "FORCE_LIQUIDATION", "BANKRUPTED"   "virtualMaxWithdrawAmount": "1627523.32459208"  // 以USD计价的最大可转出   "totalAvailableBalance":"",   "totalMarginOpenLoss":"",    "updateTime": 1657707212154 // 更新时间 }
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例