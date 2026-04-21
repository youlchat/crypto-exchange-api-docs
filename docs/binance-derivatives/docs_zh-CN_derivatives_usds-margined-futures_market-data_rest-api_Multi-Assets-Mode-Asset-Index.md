[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 多资产模式资产汇率指数

## 接口描述 ​

多资产模式资产汇率指数

## HTTP请求 ​

GET /fapi/v1/assetIndex

## 请求权重 ​

1 for a single symbol; 10 when the symbol parameter is omitted

## 请求参数 ​

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| symbol | STRING | NO | Asset pair |

## 响应示例 ​

```codeBlockLines_aHhF
{	"symbol": "ADAUSD",	"time": 1635740268004,	"index": "1.92957370",	"bidBuffer": "0.10000000", 	"askBuffer": "0.10000000", 	"bidRate": "1.73661633",	"askRate": "2.12253107",	"autoExchangeBidBuffer": "0.05000000",	"autoExchangeAskBuffer": "0.05000000",	"autoExchangeBidRate": "1.83309501",	"autoExchangeAskRate": "2.02605238"}
```

 

> 或(当不发送交易对信息)

```codeBlockLines_aHhF
[	{		"symbol": "ADAUSD",		"time": 1635740268004,		"index": "1.92957370",		"bidBuffer": "0.10000000", 		"askBuffer": "0.10000000", 		"bidRate": "1.73661633",		"askRate": "2.12253107",		"autoExchangeBidBuffer": "0.05000000",		"autoExchangeAskBuffer": "0.05000000",		"autoExchangeBidRate": "1.83309501",		"autoExchangeAskRate": "2.02605238"	}]
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例