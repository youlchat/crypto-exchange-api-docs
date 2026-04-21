[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 账户配置(USER_DATA)

查询UM账户配置

## HTTP请求 ​

GET /papi/v1/um/accountConfig

## 请求权重 ​

5

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

## 响应示例 ​

```codeBlockLines_aHhF
{       "feeTier": 0,               // 费率等级    "canTrade": true,           // 是否可以交易    "canDeposit": true,         // 是否可以存款    "canWithdraw": true,        // 是否可以提现    "dualSidePosition": true,    "updateTime": 1724416653850,            // 忽略    "multiAssetsMargin": false,    "tradeGroupId": -1}
```

 

- HTTP请求
- 请求权重
- 请求参数
- 响应示例