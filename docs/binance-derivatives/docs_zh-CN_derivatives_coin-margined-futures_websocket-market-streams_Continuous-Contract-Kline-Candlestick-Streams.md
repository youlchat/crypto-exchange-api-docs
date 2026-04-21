[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 连续合约K线

## 数据流描述 ​

K线stream逐秒推送所请求的K线种类(最新一根K线)的更新。

合约类型:

- perpetual 永续合约
- current_quarter 当季交割合约
- next_quarter 次季交割合约

订阅Kline需要提供间隔参数,最短为分钟线,最长为月线。支持以下间隔:

m -> 分钟; h -> 小时; d -> 天; w -> 周; M -> 月

- 1m
- 3m
- 5m
- 15m
- 30m
- 1h
- 2h
- 4h
- 6h
- 8h
- 12h
- 1d
- 3d
- 1w
- 1M

## Stream Name ​

<pair>_<contractType>@continuousKline_<interval>

例如:  "btcusd_next_quarter@continuousKline_1m"

## 更新速度 ​

250ms

## 响应示例 ​

```codeBlockLines_aHhF
{  "e":"continuous_kline",	// 事件类型  "E":1591261542539,		// 事件时间  "ps":"BTCUSD",			// 标的交易对  "ct":"NEXT_QUARTER",		// 合约类型   "k":{    "t":1591261500000,		// 这根K线的起始时间    "T":1591261559999,		// 这根K线的结束时间    "i":"1m",				// K线间隔    "f":606400,				// 这根K线期间第一个UpdateId    "L":606430,				// 这根K线期间末一笔UpdateId    "o":"9638.9",			// 这根K线期间第一笔成交价    "c":"9639.8",			// 这根K线期间末一笔成交价    "h":"9639.8",			// 这根K线期间最高成交价    "l":"9638.6",			// 这根K线期间最低成交价    "v":"156",				// 这根K线期间成交量    "n":31,					// 这根K线期间成交笔数    "x":false,				// 这根K线是否完结(是否已经开始下一根K线)    "q":"1.61836886",		// 这根K线期间成交额(标的数量)    "V":"73",				// 主动买入的成交量    "Q":"0.75731156",		// 主动买入的成交额(标的数量)    "B":"0"					// 忽略此参数  }}
```

 

- 数据流描述
- Stream Name
- 更新速度
- 响应示例