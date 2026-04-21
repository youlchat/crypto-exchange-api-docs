[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 网格更新推送

## 事件描述 ​

GRID_UPDATE 在网格子订单有部份或是完全成交时更新。

策略状态

- NEW
- WORKING
- CANCELLED
- EXPIRED

## URL PATH ​

/private

## 事件类型 ​

GRID_UPDATE

## 响应示例 ​

```codeBlockLines_aHhF
{	"e": "GRID_UPDATE", // 事件类型	"T": 1669262908216, // 撮合时间	"E": 1669262908218, // 事件时间	"gu": {			"si": 176057039, // 策略 ID			"st": "GRID", // 策略类型			"ss": "WORKING", // 策略状态			"s": "BTCUSDT", // 交易对			"r": "-0.00300716", // 已实现 PNL			"up": "16720", // 未配对均价			"uq": "-0.001", // 未配对数量			"uf": "-0.00300716", // 未配对手续费			"mp": "0.0", // 已配对 PNL			"ut": 1669262908197 // 更新时间		}}
```

 

- 事件描述
- URL PATH
- 事件类型
- 响应示例