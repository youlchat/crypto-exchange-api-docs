[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 有限档深度信息

## 数据流描述 ​

推送有限档深度信息。levels表示几档买卖单信息, 可选5/10/20档

## URL PATH ​

/public

## Stream Name ​

<symbol>@depth<level>@100ms 或 <symbol>@depth<level>@500ms

## 更新速度 ​

100ms 或 500ms

## 响应示例 ​

```codeBlockLines_aHhF
{    "e": "depthUpdate",            // 时间类型    "E": 1762866729459,            // 事件时间    "T": 1762866729358,            // 撮合时间    "s": "BTC-251123-126000-C",    // 交易对    "U": 465,                      // 从上次推送至今新增的第一个 update Id    "u": 465,                      // 从上次推送至今新增的第一个 update Id    "pu": 464,                     // 上次推送的最后一个update Id(即上条消息的‘u’)    "b": [                         // 买方        [            "1100.000",            "0.6000"        ]            ],    "a": [                         // 卖方        [            "1300.000",            "0.6000"        ]    ]}
```

 

- 数据流描述
- URL PATH
- Stream Name
- 更新速度
- 响应示例