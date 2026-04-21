[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 账户余额 (USER_DATA)

查询账户余额

## 方式 ​

account.balance

## 请求 ​

```codeBlockLines_aHhF
{  "id": "9328e612-1560-4108-979e-283bf85b5acb",  "method": "account.balance",  "params": {    "apiKey": "",    "timestamp": 1727810404936,    "signature": "0f04368b2d22aafd0ggc8809ea34297eff602272917b5f01267db4efbc1c9422"   }}
```

 

## 请求权重 ​

5

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

## 响应示例 ​

```codeBlockLines_aHhF
{  "id": "9328e612-1560-4108-979e-283bf85b5acb",  "status": 200,  "result": [    {      "accountAlias": "fWAuTiuXoCuXmY",      "asset": "WLD",      "balance": "0.00000000",      "withdrawAvailable": "0.00000000",      "crossWalletBalance": "0.00000000",      "crossUnPnl": "0.00000000",      "availableBalance": "0.00000000",      "updateTime": 0    },    // ... ...  ],  "rateLimits": [    {      "rateLimitType": "REQUEST_WEIGHT",      "interval": "MINUTE",      "intervalNum": 1,      "limit": 2400,      "count": 10    }  ]}
```

 

- 方式
- 请求
- 请求权重
- 请求参数
- 响应示例