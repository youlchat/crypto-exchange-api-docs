[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 有限档深度信息

## 数据流描述 ​

推送有限档深度信息。levels表示几档买卖单信息, 可选 5/10/20档

## Stream Name ​

<symbol>@depth<levels> 或 <symbol>@depth<levels>@500ms 或 <symbol>@depth<levels>@100ms .

## 更新速度 ​

250ms 或 500ms 或 100ms

## Response Example ​

```codeBlockLines_aHhF
{  "e":"depthUpdate",		// 事件类型  "E":1591269996801,		// 事件时间  "T":1591269996646,		// 撮合时间  "s":"BTCUSD_200626",		// 交易对  "ps":"BTCUSD",			// 标的交易对  "U":17276694,  "u":17276701,  "pu":17276678,  "b":[						// 买方    [      "9523.0",				// 价格      "5"					// 数量    ],    [      "9522.8",      "8"    ],    [      "9522.6",      "2"    ],    [      "9522.4",      "1"    ],    [      "9522.0",      "5"    ]  ],  "a":[						// 卖方    [      "9524.6",				// 价格      "2"					// 数量    ],    [      "9524.7",      "3"    ],    [      "9524.9",      "16"    ],    [      "9525.1",      "10"    ],    [      "9525.3",      "6"    ]  ]}
```

 

- 数据流描述
- Stream Name
- 更新速度
- Response Example