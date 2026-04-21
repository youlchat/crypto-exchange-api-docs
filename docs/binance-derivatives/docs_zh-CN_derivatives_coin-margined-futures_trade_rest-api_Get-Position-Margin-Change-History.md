[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 逐仓保证金变动历史(TRADE)

## 接口描述 ​

逐仓保证金变动历史

## HTTP请求 ​

GET /dapi/v1/positionMargin/history

## 请求权重 ​

1

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| symbol | STRING | YES | 交易对 |
| type | INT | NO | 调整方向 1: 增加逐仓保证金,2: 减少逐仓保证金 |
| startTime | LONG | NO | 起始时间 |
| endTime | LONG | NO | 结束时间 |
| limit | INT | NO | 返回的结果集数量 默认值: 50 |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

## 响应示例 ​

```codeBlockLines_aHhF
[	{		"amount": "23.36332311", // 数量	  	"asset": "BTC", // 资产	  	"symbol": "BTCUSD_200925", // 交易对	  	"time": 1578047897183, // 时间	  	"type": 1,  // 调整方向	  	"positionSide": "BOTH"  // 持仓方向	},	{		"amount": "100",	  	"asset": "BTC",	  	"symbol": "BTCUSD_200925",	  	"time": 1578047900425,	  	"type": 1,	  	"positionSide": "LONG" 	}]
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例