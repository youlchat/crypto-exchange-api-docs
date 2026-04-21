[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 获取CM账户信息(USER_DATA)

## 接口描述 ​

获取现有CM账户资产和仓位信息

## HTTP请求 ​

GET /papi/v1/cm/account

## 请求权重 ​

5

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

## 响应示例 ​

```codeBlockLines_aHhF
{    "assets": [        {            "asset": "BTC",  // 资产            "crossWalletBalance": "0.00241969",  // 全仓账户余额            "crossUnPnl": "0.00000000",  // 全仓持仓未实现盈亏            "maintMargin": "0.00000000",    // 维持保证金            "initialMargin": "0.00000000",  // 当前所需起始保证金            "positionInitialMargin": "0.00000000",  // 持仓所需起始保证金(基于最新标记价格)            "openOrderInitialMargin": "0.00000000",  // 当前挂单所需起始保证金(基于最新标记价格)e            "updateTime": 1625474304765 // 更新时间         }     ],     "positions": [         {            "symbol": "BTCUSD_201225",            "positionAmt":"0",              "initialMargin": "0",            "maintMargin": "0",            "unrealizedProfit": "0.00000000",            "positionInitialMargin": "0",            "openOrderInitialMargin": "0",            "leverage": "125",            "positionSide": "BOTH",            "entryPrice": "0.0",            "maxQty": "50",              "updateTime": 0        }     ]}
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例