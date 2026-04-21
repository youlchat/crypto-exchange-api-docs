[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# listenKey过期推送

## 事件描述 ​

当前连接使用的有效listenKey过期时，user data stream 将会推送此事件。

注意:

- 此事件与 websocket 连接中断没有必然联系
- 只有正在连接中的有效 listenKey 过期时才会收到此消息
- 收到此消息后 user data stream 将不再更新，直到用户使用新的有效的 listenKey

## URL PATH ​

/private

## 事件类型 ​

listenKeyExpired

## 响应示例 ​

```codeBlockLines_aHhF
{    "e": "listenKeyExpired",    // 事件类型    "E": "1736996475556",       // 事件时间    "listenKey":"WsCMN0a4KHUPTQuX6IUnqEZfB1inxmv1qR4kbf1LuEjur5VdbzqvyxqG9TSjVVxv"}
```

 

- 事件描述
- URL PATH
- 事件类型
- 响应示例