[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 最新现货指数价格和Mark Price

## 接口描述 ​

查询最新现货指数价格和Mark Price

## HTTP请求 ​

GET /dapi/v1/premiumIndex

## 请求权重 ​

10

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| symbol | STRING | NO | 交易对 |
| pair | STRING | NO | 标的交易对 |

## 响应示例 ​

```codeBlockLines_aHhF
[	{		"symbol": "BTCUSD_PERP",	// 交易对  		"pair": "BTCUSD",			// 基础标的  		"markPrice": "11029.69574559",	// 标记价格  		"indexPrice": "10979.14437500",	// 指数价格  		"estimatedSettlePrice": "10981.74168236",  // 预估结算价,仅在交割开始前最后一小时有意义  		"lastFundingRate": "0.00071003",	  // 最近更新的资金费率,只对永续合约有效，其他合约返回""  		"interestRate": "0.00010000",		// 标的资产基础利率,只对永续合约有效，其他合约返回""  		"nextFundingTime": 1596096000000,	 // 下次资金费时间，只对永续合约有效，其他合约返回0  		"time": 1596094042000	// 更新时间  	}, 	{ 		"symbol": "BTCUSD_200925",	 		"pair": "BTCUSD",  		"markPrice": "12077.01343750",  		"indexPrice": "10979.10312500",  		"estimatedSettlePrice": "10981.74168236",  		"lastFundingRate": "",  		"interestRate": "",  		"nextFundingTime": 0,  		"time": 1596094042000  	}]
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例