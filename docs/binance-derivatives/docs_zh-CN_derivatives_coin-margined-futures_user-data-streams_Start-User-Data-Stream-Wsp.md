[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# Websocket API生成listenKey (USER_STREAM)

## 接口描述 ​

创建一个新的user data stream，返回值为一个listenKey，即websocket订阅的stream名称。如果该帐户具有有效的 listenKey ，则将返回该 listenKey 并将其有效期延长60分钟。

## 方式 ​

userDataStream.start

## 请求 ​

```codeBlockLines_aHhF
{  "id": "d3df8a61-98ea-4fe0-8f4e-0fcea5d418b0",  "method": "userDataStream.start",  "params": {    "apiKey": "vmPUZE6mv9SD5VNHk4HlWFsOr6aKE2zvsw0MuIgwCIPy6utIco14y7Ju91duEh8A"  }}
```

 

## 请求权重 ​

1

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| apiKey | STRING | NO | 如果未通过 session.logon 对会话进行身份验证，则为必需 |

## 响应示例 ​

```codeBlockLines_aHhF
{  "id": "d3df8a61-98ea-4fe0-8f4e-0fcea5d418b0",  "status": 200,  "result": {    "listenKey": "xs0mRXdAKlIPDRFrlPcw0qI41Eh3ixNntmymGyhrhgqo7L6FuLaWArTD7RLP"  },   "rateLimits": [    {      "rateLimitType": "REQUEST_WEIGHT",      "interval": "MINUTE",      "intervalNum": 1,      "limit": 2400,      "count": 2    }  ]}
```

 

- 接口描述
- 方式
- 请求
- 请求权重
- 请求参数
- 响应示例