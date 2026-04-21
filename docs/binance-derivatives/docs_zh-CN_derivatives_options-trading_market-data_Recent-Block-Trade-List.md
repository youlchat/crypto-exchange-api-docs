[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 大宗交易历史

## 接口描述 ​

查询最近的大宗交易历史

## HTTP请求 ​

GET /eapi/v1/blockTrades

## 请求权重 ​

5

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| symbol | STRING | NO | 交易对，如 BTC-200730-9000-C |
| limit | INT | NO | 查询数量，默认100最大500 |

## 响应示例 ​

```codeBlockLines_aHhF
[	{		"id": 1125899906901081078,		"tradeId": 389,		"symbol": "ETH-250725-1200-P",		"price": "342.40",		"qty": "-2167.20",		"quoteQty": "-4.90",		"side": -1,		"time": 1733950676483	},	{		"id": 1125899906901080972,		"tradeId": 161,		"symbol": "XRP-250904-0.086-P",		"price": "3.0",		"qty": "-6.0",		"quoteQty": "-2.02",		"side": -1,		"time": 1733950488444	}]
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例