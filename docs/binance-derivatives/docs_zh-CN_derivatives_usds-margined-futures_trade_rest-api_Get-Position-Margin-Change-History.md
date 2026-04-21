[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 逐仓保证金变动历史(TRADE)

## 接口描述 ​

查询逐仓保证金变动历史

## HTTP请求 ​

GET /fapi/v1/positionMargin/history

## 请求权重 ​

1

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| symbol | STRING | YES | 交易对 |
| type | INT | NO | 调整方向 1: 增加逐仓保证金，2: 减少逐仓保证金 |
| startTime | LONG | NO | 起始时间 |
| endTime | LONG | NO | 结束时间，默认为当前时间 |
| limit | INT | NO | 返回的结果集数量 默认值: 500 |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

> - startTime 与 endTime 间隔不能超过30天
> - 支持查询不超过1个月的合约数据

## 响应示例 ​

```codeBlockLines_aHhF
[	{	    "symbol": "BTCUSDT", // 交易对	  	"type": 1, 	// 调整方向		"deltaType": "USER_ADJUST", // 划转类型		"amount": "23.36332311", // 数量	  	"asset": "USDT", // 资产	  	"time": 1578047897183, // 时间	  	"positionSide": "BOTH"  // 持仓方向	},	{		"symbol": "BTCUSDT",	  	"type": 1, 		"deltaType": "USER_ADJUST",		"amount": "100",	  	"asset": "USDT",	  	"time": 1578047900425,	  	"positionSide": "LONG" 	}]
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例