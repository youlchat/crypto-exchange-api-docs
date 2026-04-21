[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 获取账户损益资金流水(USER_DATA)

## 接口描述 ​

获取账户损益资金流水

## HTTP请求 ​

GET /dapi/v1/income

## 请求权重 ​

20

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| symbol | STRING | NO | 交易对 |
| incomeType | STRING | NO | 收益类型 "TRANSFER","WELCOME_BONUS", "FUNDING_FEE", "REALIZED_PNL", "COMMISSION", "INSURANCE_CLEAR", "DELIVERED_SETTELMENT" |
| startTime | LONG | NO | 起始时间 |
| endTime | LONG | NO | 结束时间 |
| page | INT | NO | 分页数 |
| limit | INT | NO | 返回的结果集数量 默认值:100 最大值:1000 |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

> - 如果 incomeType 没有发送,返回所有类型账户损益资金流水。
> - "trandId" 在相同用户的同一种收益流水类型中是唯一的。
> - startTime 与 endTime 间隔不能超过1年回

## 响应示例 ​

```codeBlockLines_aHhF
[	{    	"symbol": "", // 交易对,仅针对涉及交易对的资金流    	"incomeType": "TRANSFER",	// 资金流类型    	"income": "-0.37500000", // 资金流数量,正数代表流入,负数代表流出    	"asset": "BTC", // 资产内容    	"info":"WITHDRAW", // 备注信息,取决于流水类型    	"time": 1570608000000, // 时间    	"tranId":"9689322392",		// 划转ID    	"tradeId":""					// 引起流水产生的原始交易ID	},	{   		"symbol": "BTCUSD_200925",    	"incomeType": "COMMISSION",     	"income": "-0.01000000",    	"asset": "BTC",    	"info":"",    	"time": 1570636800000,    	"tranId":"9689322392",		    	"tradeId":"2059192"						}]
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例