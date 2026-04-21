[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 增量深度信息stream

## 数据流描述 ​

orderbook的变化部分，推送间隔250毫秒，500毫秒，100毫秒(如有刷新)

## Stream Name ​

<symbol>@depth OR <symbol>@depth@500ms OR <symbol>@depth@100ms

## 更新速度 ​

250ms 或 500ms 或 100ms

## 响应示例 ​

```codeBlockLines_aHhF
{  "e": "depthUpdate",			// 事件类型  "E": 1591270260907,			// 事件时间  "T": 1591270260891,			// 撮合时间  "s": "BTCUSD_200626",			// 交易对  "ps": "BTCUSD",				// 标的交易对  "U": 17285681,				// 从上次推送至今新增的第一个 update Id  "u": 17285702,				// 从上次推送至今新增的最后一个 update Id  "pu": 17285675,				// 上次推送的最后一个update Id(即上条消息的‘u’)  "b": [						// 变动的买单深度    [      "9517.6",					// 价格      "10"						// 数量    ]  ],  "a": [						// 变动的卖单深度    [      "9518.5",					// 价格      "45"						// 数量    ]  ]}
```

 

- 数据流描述
- Stream Name
- 更新速度
- 响应示例