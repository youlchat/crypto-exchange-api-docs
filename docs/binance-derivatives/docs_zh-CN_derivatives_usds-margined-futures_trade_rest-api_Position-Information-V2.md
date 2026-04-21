[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 用户持仓风险V2 (USER_DATA)

## 接口描述 ​

查询持仓风险

## HTTP请求 ​

GET /fapi/v2/positionRisk

## 请求权重 ​

5

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| symbol | STRING | NO |  |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

注意

> - 请与账户推送信息 ACCOUNT_UPDATE 配合使用，以满足您的及时性和准确性需求。

## 响应示例 ​

> 单向持仓模式下：

```codeBlockLines_aHhF
[  	{  		"entryPrice": "0.00000", // 开仓均价		"breakEvenPrice": "0.0",  // 盈亏平衡价  		"marginType": "isolated", // 逐仓模式或全仓模式  		"isAutoAddMargin": "false",  		"isolatedMargin": "0.00000000",	// 逐仓保证金  		"leverage": "10", // 当前杠杆倍数  		"liquidationPrice": "0", // 参考强平价格  		"markPrice": "6679.50671178",	// 当前标记价格  		"maxNotionalValue": "20000000", // 当前杠杆倍数允许的名义价值上限  		"positionAmt": "0.000", // 头寸数量，符号代表多空方向, 正数为多，负数为空  		"notional": "0",  		"isolatedWallet": "0",  		"symbol": "BTCUSDT", // 交易对  		"unRealizedProfit": "0.00000000", // 持仓未实现盈亏  		"positionSide": "BOTH", // 持仓方向  		"updateTime": 1625474304765   // 更新时间  	}]
```

 

> 双向持仓模式下：

```codeBlockLines_aHhF
[    {        "symbol": "BTCUSDT", // 交易对        "positionAmt": "0.001", // 头寸数量，符号代表多空方向, 正数为多，负数为空        "entryPrice": "22185.2", // 开仓均价		"breakEvenPrice": "0.0",  // 盈亏平衡价        "markPrice": "21123.05052574", // 当前标记价格        "unRealizedProfit": "-1.06214947", // 持仓未实现盈亏        "liquidationPrice": "19731.45529116", // 参考强平价格        "leverage": "4", // 当前杠杆倍数        "maxNotionalValue": "100000000", // 当前杠杆倍数允许的名义价值上限        "marginType": "cross", // 逐仓模式或全仓模式        "isolatedMargin": "0.00000000", // 逐仓保证金        "isAutoAddMargin": "false",        "positionSide": "LONG", // 持仓方向        "notional": "21.12305052",        "isolatedWallet": "0",        "updateTime": 1655217461579 //更新时间    },    {        "symbol": "BTCUSDT",        "positionAmt": "0.000",        "entryPrice": "0.0",        "breakEvenPrice": "0.0",          "markPrice": "21123.05052574",        "unRealizedProfit": "0.00000000",        "liquidationPrice": "0",        "leverage": "4",        "maxNotionalValue": "100000000",        "marginType": "cross",        "isolatedMargin": "0.00000000",        "isAutoAddMargin": "false",        "positionSide": "SHORT",        "notional": "0",        "isolatedWallet": "0",        "updateTime": 0    }]
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例