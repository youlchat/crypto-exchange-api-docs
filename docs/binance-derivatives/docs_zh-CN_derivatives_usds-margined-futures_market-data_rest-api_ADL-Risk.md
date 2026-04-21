[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 自动减仓风险评级

## 接口描述 ​

查询symbol级别的 ADL 风险评级。
ADL 风险评级用于衡量在发生强平时触发 ADL 的可能性，该评级会综合考虑该symbol的保险基金余额、仓位集中度、盘口深度、价格波动率、平均杠杆水平、未实现盈亏以及保证金利用率。
风险等级分为高、中、低，每半小时更新一次。

## HTTP请求 ​

GET /fapi/v1/symbolAdlRisk

## 请求权重 ​

1

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| symbol | STRING | NO | 交易对 |

## 响应示例 ​

> 响应:

```codeBlockLines_aHhF
{	"symbol": "BTCUSDT",	"adlRisk": "low",  // 自动减仓风险评级	"updateTime": 1597370495002}
```

 

> 当不指定symbol时相应

```codeBlockLines_aHhF
[	{	    "symbol": "BTCUSDT",	    "adlRisk": "low",  // 自动减仓风险评级	    "updateTime": 1597370495002	},	{	    "symbol": "ETHUSDT",	    "adlRisk": "high", // 自动减仓风险评级	    "updateTime": 1597370495004	}]
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例