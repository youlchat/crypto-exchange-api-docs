[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 增量深度信息

## 数据流描述 ​

orderbook 的变化部分，推送间隔 250 毫秒,500 毫秒，100 毫秒(如有刷新)

## URL PATH ​

/public

## Stream Name ​

<symbol>@depth OR <symbol>@depth@500ms OR <symbol>@depth@100ms

注意： 响应消息不包含RPI订单，其不可见。

## 更新速度 ​

250ms 或 500ms 或 100ms

## 响应示例 ​

```codeBlockLines_aHhF
{  "e": "depthUpdate", 	// 事件类型  "E": 123456789,     	// 事件时间  "T": 123456788,     	// 撮合时间  "s": "BNBUSDT",      	// 交易对  "U": 157,           	// 从上次推送至今新增的第一个 update Id  "u": 160,           	// 从上次推送至今新增的最后一个 update Id  "pu": 149,          	// 上次推送的最后一个update Id(即上条消息的‘u’)  "b": [              	// 变动的买单深度    [      "0.0024",       	// 价格      "10"           	// 数量    ]  ],  "a": [              	// 变动的卖单深度    [      "0.0026",       	// 价格      "100"          	// 数量    ]  ]}
```

 

- 数据流描述
- URL PATH
- Stream Name
- 更新速度
- 响应示例