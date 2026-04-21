[跳到主要内容](#__docusaurus_skipToContent_fallback)

用户数据流 中的非 SBE 会话事件以 JSON 格式在 text 帧 中发送，每帧一个事件。

SBE 会话 中的事件将作为 二进制帧 发送。

有关如何在 WebSocket API 中订阅用户数据流的详细信息，请参阅 订阅用户数据流 。

事件示例:

```codeBlockLines_aHhF
{    "subscriptionId": 0,    "event": {        "e": "outboundAccountPosition",        "E": 1728972148778,        "u": 1728972148778,        "B": [            {                "a": "BTC",                "f": "11818.00000000",                "l": "182.00000000"            },            {                "a": "USDT",                "f": "10580.00000000",                "l": "70.00000000"            }        ]    }}
```

 

事件字段:

| 名称 | 类型 | 是否必须 | 描述 |
| --- | --- | --- | --- |
| event | OBJECT | YES | 事件 payload。请看 用户数据流 |
| subscriptionId | INT | NO | 用以标识事件来自于哪个订阅。详见 用户数据流订阅 |