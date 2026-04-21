[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# Balance和Position更新推送

## 事件描述 ​

账户更新事件的 event type 固定为 ACCOUNT_UPDATE

- 仅当账户信息有变动时,才会推送此事件。
- 订单状态变化没有引起账户和持仓变化的,不会推送此事件。
- position 信息：所有symbol推送。
- 字段"m"代表了事件推出的原因，包含了以下可能类型: DEPOSIT WITHDRAW ORDER FUNDING_FEE ADJUSTMENT INSURANCE_CLEAR ADMIN_DEPOSIT ADMIN_WITHDRAW MARGIN_TRANSFER MARGIN_TYPE_CHANGE ASSET_TRANSFER COIN_SWAP_DEPOSIT COIN_SWAP_WITHDRAW
- 字段"bc"代表了钱包余额的改变量，即 balance change，但注意其不包含仓位盈亏及交易手续费。

## 事件类型 ​

ACCOUNT_UPDATE

## 响应示例 ​

```codeBlockLines_aHhF
{  "e": "ACCOUNT_UPDATE",				// 事件类型  "E": 1564745798939,            		// 事件时间  "T": 1564745798938,           		// 撮合时间  "i": "SfsR",							// 账户唯一识别码 accountAlias  "a":                          		// 账户更新事件    {      "m":"ORDER",						// 事件推出原因       "B":[                     		// 余额信息        {          "a":"BTC",           		// 资产名称          "wb":"122624.12345678",    	// 钱包余额          "cw":"100.12345678",			// 除去逐仓保证金的钱包余额          "bc":"50.12345678"			// 除去盈亏与交易手续费以外的钱包余额改变量        },        {          "a":"ETH",                     "wb":"1.00000000",          "cw":"0.00000000",          "bc":"-49.12345678"        }      ],      "P":[       {          "s":"BTCUSD_200925",          	// 交易对          "pa":"0",               	// 仓位          "ep":"0.0",            // 入仓价格          "bep":"0.0",               // 盈亏平衡价          "cr":"200",             	// (费前)累计实现损益          "up":"0",						// 持仓未实现盈亏          "mt":"isolated",				// 保证金模式          "iw":"0.00000000",			// 若为逐仓,仓位保证金          "ps":"BOTH"					// 持仓方向       },       {        	"s":"BTCUSD_200925",        	"pa":"20",        	"ep":"6563.6",            "bep":"6563.7",               // 盈亏平衡价        	"cr":"0",        	"up":"2850.21200000",        	"mt":"isolated",        	"iw":"13200.70726908",        	"ps":"LONG"      	 },       {        	"s":"BTCUSD_200925",        	"pa":"-10",        	"ep":"6563.8",            "bep":"6563.6",               // 盈亏平衡价        	"cr":"-45.04000000",        	"up":"-1423.15600000",        	"mt":"isolated",        	"iw":"6570.42511771",        	"ps":"SHORT"       }      ]    }}
```

 

- 事件描述
- 事件类型
- 响应示例