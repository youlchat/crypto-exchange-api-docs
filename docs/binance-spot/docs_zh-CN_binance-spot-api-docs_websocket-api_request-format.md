[跳到主要内容](#__docusaurus_skipToContent_fallback)

请求必须在 text 帧 中以 JSON 格式发送，每帧一个请求。

请求示例:

```codeBlockLines_aHhF
{    "id": "e2a85d9f-07a5-4f94-8d5f-789dc3deb097",    "method": "order.place",    "params": {        "symbol": "BTCUSDT",        "side": "BUY",        "type": "LIMIT",        "price": "0.1",        "quantity": "10",        "timeInForce": "GTC",        "timestamp": 1655716096498,        "apiKey": "T59MTDLWlpRW16JVeZ2Nju5A5C98WkMm8CSzWC4oqynUlTm1zXOxyauT8LmwXEv9",        "signature": "5942ad337e6779f2f4c62cd1c26dba71c91514400a24990a3e7f5edec9323f90"    }}
```

 

请求字段:

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| id | INT / STRING / null | YES | 任意的 ID 用于匹配对请求的响应 |
| method | STRING | YES | 请求函数名称 |
| params | OBJECT | NO | 请求参数。如果没有参数可以省略 |

- 请求 id 是任意的。可以使用 UUID、顺次 ID、当前时间戳等。
服务器不会以任何方式解释 id ，只是在响应中回显它。 可以在一个会话中自由重复使用 ID，不过请注意不要一次发送多个具有相同 ID 的请求，因为否则可能无法区分响应。
- 请求函数名称可以以显式版本为前缀，例如： "v3/order.place"
- params 的顺序不重要。