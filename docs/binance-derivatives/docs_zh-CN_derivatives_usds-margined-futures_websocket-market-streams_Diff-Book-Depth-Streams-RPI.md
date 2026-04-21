[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# RPI增量深度信息

## 数据流描述 ​

orderbook 的变化部分，包含RPI订单，推送间隔 500 毫秒

## URL PATH ​

/public

## Stream Name ​

<symbol>@rpiDepth@500ms

注意： 响应消息包含RPI订单数量。如果增量数据的推送出现数量=0时，这意味着该价位的订单全部成交或者全部撤销，亦或该价位的RPI订单因价格交叉而隐藏

## 更新速度 ​

500ms

## 响应示例 ​

```codeBlockLines_aHhF
{  "e": "depthUpdate", 	// 事件类型  "E": 123456789,     	// 事件时间  "T": 123456788,     	// 撮合时间  "s": "BNBUSDT",      	// 交易对  "U": 157,           	// 从上次推送至今新增的第一个 update Id  "u": 160,           	// 从上次推送至今新增的最后一个 update Id  "pu": 149,          	// 上次推送的最后一个update Id(即上条消息的‘u’)  "b": [              	// 变动的买单深度    [      "0.0024",       	// 价格      "10"           	// 数量    ]  ],  "a": [              	// 变动的卖单深度    [      "0.0026",       	// 价格      "100"          	// 数量    ]  ]}
```

 

- 数据流描述
- URL PATH
- Stream Name
- 更新速度
- 响应示例