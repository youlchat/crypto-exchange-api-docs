[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 综合指数交易对信息

## 接口描述 ​

获取交易对为综合指数的基础成分信息。

## HTTP请求 ​

GET /fapi/v1/indexInfo

## 请求权重 ​

1

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| symbol | STRING | NO |  |

## 响应示例 ​

```codeBlockLines_aHhF
[	{ 		"symbol": "DEFIUSDT",		"time": 1589437530011,    // 请求时间		"component": "baseAsset", //成分资产		"baseAssetList":[			{				"baseAsset":"BAL",	  // 基础资产				"quoteAsset": "USDT", // 报价资产				"weightInQuantity":"1.04406228",  //权重(数量)				"weightInPercentage":"0.02783900" //权重(比例)			},			{				"baseAsset":"BAND",				"quoteAsset": "USDT", 				"weightInQuantity":"3.53782729",				"weightInPercentage":"0.03935200"			}		]	}]
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例