[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 账户余额(USER_DATA)

## 接口描述 ​

查询账户余额

## HTTP请求 ​

GET /dapi/v1/balance

## 请求权重 ​

1

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

## 响应示例 ​

```codeBlockLines_aHhF
[ 	{ 		"accountAlias": "SgsR",    // 账户唯一识别码 		"asset": "BTC",		// 资产 		"balance": "0.00250000",	// 账户余额 		"withdrawAvailable": "0.00250000", // 最大可提款金额,同`GET /dapi/account`中"maxWithdrawAmount" 		"crossWalletBalance": "0.00241969", // 全仓账户余额  		"crossUnPnl": "0.00000000",	// 全仓持仓未实现盈亏  		"availableBalance": "0.00241969",	 // 可用下单余额 		"updateTime": 1592468353979	}]
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例