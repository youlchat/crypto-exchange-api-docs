[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 用户持仓风险 (USER_DATA)

## 接口描述 ​

查询持仓风险

## 方式 ​

account.position

## 请求 ​

```codeBlockLines_aHhF
{  "id": "233b8741-a96d-48e8-8ce1-160f43548aeb",  "method": "account.position",  "params": {    "apiKey": "",    "pair": "BTCUSD",    "timestamp": 1727825241779,    "signature": "0f04368b2d22aafd0ggc8809ea34297eff602272917b5f01267db4efbc1c9422"   }}
```

 

## 请求权重 ​

5

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| marginAsset | STRING | NO |  |
| pair | STRING | NO |  |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

注意

> - 请与账户推送信息 ACCOUNT_UPDATE 配合使用，以满足您的及时性和准确性需求。

## 响应示例 ​

```codeBlockLines_aHhF
{    "id": "233b8741-a96d-48e8-8ce1-160f43548aeb",    "status": 200,    "result": [        {            "symbol": "BTCUSD_PERP",            "positionAmt": "0",            "entryPrice": "0.00000000",            "markPrice": "62297.60417296",            "unRealizedProfit": "0.00000000",            "liquidationPrice": "0",            "leverage": "7",            "maxQty": "100",            "marginType": "cross",            "isolatedMargin": "0.00000000",            "isAutoAddMargin": "false",            "positionSide": "BOTH",            "notionalValue": "0",            "isolatedWallet": "0",            "updateTime": 1726731195634,            "breakEvenPrice": "0.00000000"        },      // ... ...    ],    "rateLimits": [        {            "rateLimitType": "REQUEST_WEIGHT",            "interval": "MINUTE",            "intervalNum": 1,            "limit": 2400,            "count": 10        }    ]}
```

 

- 接口描述
- 方式
- 请求
- 请求权重
- 请求参数
- 响应示例