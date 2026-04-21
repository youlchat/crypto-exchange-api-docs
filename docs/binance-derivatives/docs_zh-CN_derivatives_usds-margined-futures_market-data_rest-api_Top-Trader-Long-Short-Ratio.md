[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 大户持仓量多空比

## 接口描述 ​

大户的多头和空头总持仓量占比，大户指保证金余额排名前20%的用户。
多仓持仓量比例 = 大户多仓持仓量 / 大户总持仓量
空仓持仓量比例 = 大户空仓持仓量 / 大户总持仓量
多空持仓量比值 = 多仓持仓量比例 / 空仓持仓量比例

## HTTP请求 ​

GET /futures/data/topLongShortPositionRatio

## 请求权重 ​

0

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| symbol | STRING | YES |  |
| period | ENUM | YES | "5m","15m","30m","1h","2h","4h","6h","12h","1d" |
| limit | LONG | NO | default 30, max 500 |
| startTime | LONG | NO |  |
| endTime | LONG | NO |  |

> - 若无 startime 和 endtime 限制， 则默认返回当前时间往前的limit值
> - 仅支持最近30天的数据
> - IP限频为1000次/5min

## 响应示例 ​

```codeBlockLines_aHhF
[    {          "symbol":"BTCUSDT",	      "longShortRatio":"1.4342",// 大户多空持仓量比值	      "longAccount": "0.5344", // 大户多仓持仓量比例	      "shortAccount":"0.4238", // 大户空仓持仓量比例	      "timestamp":"1583139600000"         },          {                  "symbol":"BTCUSDT",	      "longShortRatio":"1.4337",	      "longAccount": "0.5891", 	      "shortAccount":"0.4108", 	                	      "timestamp":"1583139900000"	                       },   	    ]
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例