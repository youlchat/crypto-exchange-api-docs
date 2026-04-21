[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# Websocket API延长listenKey有效期(USER_STREAM)

## 接口描述 ​

有效期延长至本次调用后60分钟

## 方式 ​

userDataStream.ping

## 请求 ​

```codeBlockLines_aHhF
{  "id": "815d5fce-0880-4287-a567-80badf004c74",  "method": "userDataStream.ping",  "params": {    "apiKey": "vmPUZE6mv9SD5VNHk9HlWFsOr9aLE2zvsw0MuIgwCIPy8atIco14y7Ju91duEh8A"   }}
```

 

## 请求权重 ​

1

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| apiKey | STRING | NO | 如果未通过 session.logon 对会话进行身份验证，则为必需 |

## 响应示例 ​

```codeBlockLines_aHhF
{  "id": "815d5fce-0880-4287-a567-80badf004c74",  "status": 200,  "result": {    "listenKey": "3HBntNTepshgEdjIwSUIBgB9keLyOCg5qv3n6bYAtktG8ejcaW5HXz9Vx1JgIieg"  },  "rateLimits": [    {      "rateLimitType": "REQUEST_WEIGHT",      "interval": "MINUTE",      "intervalNum": 1,      "limit": 2400,      "count": 2    }  ]}
```

 

- 接口描述
- 方式
- 请求
- 请求权重
- 请求参数
- 响应示例