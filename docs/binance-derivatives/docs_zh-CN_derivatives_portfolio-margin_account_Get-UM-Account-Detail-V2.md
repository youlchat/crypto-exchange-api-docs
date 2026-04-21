[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 获取UM账户信息V2(USER_DATA)

## 接口描述 ​

现有UM账户资产和仓位信息

## HTTP请求 ​

GET /papi/v2/um/account

## 请求权重 ​

5

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

## 响应示例 ​

```codeBlockLines_aHhF
{       "assets": [        {            "asset": "USDT",            // 资产            "crossWalletBalance": "23.72469206",      // 全仓账户余额            "crossUnPnl": "0.00000000",    // 全仓持仓未实现盈亏            "maintMargin": "0.00000000",   // 维持保证金            "initialMargin": "0.00000000", // 当前所需起始保证金            "positionInitialMargin": "0.00000000",  //持仓所需起始保证金(基于最新标记价格)            "openOrderInitialMargin": "0.00000000", //当前挂单所需起始保证金(基于最新标记价格)            "updateTime": 1625474304765 // 更新时间        }    ],    "positions": [  // 头寸，将返回所有市场symbol。        //根据用户持仓模式展示持仓方向，即单向模式下只返回BOTH持仓情况，双向模式下只返回 LONG 和 SHORT 持仓情况        {            "symbol": "BTCUSDT",    // 交易对            "initialMargin": "0",   // 当前所需起始保证金(基于最新标记价格)            "maintMargin": "0",     // 维持保证金            "unrealizedProfit": "0.00000000",  // 持仓未实现盈亏            "positionSide": "BOTH",     // 持仓方向            "positionAmt": "0",         //  持仓数量            "updateTime": 0,           // 更新时间            "notional": "86.98650000"        }    ]}
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例