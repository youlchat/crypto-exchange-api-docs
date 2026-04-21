[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 生成listenKey (USER_STREAM)

## 接口描述 ​

创建一个新的user data stream，返回值为一个listenKey，即websocket订阅的stream名称。如果该帐户具有有效的 listenKey ，则将返回该 listenKey 并将其有效期延长60分钟。

## HTTP请求 ​

POST /eapi/v1/listenKey

## 请求权重 ​

1

## 请求参数 ​

None

## 响应示例 ​

```codeBlockLines_aHhF
{  "listenKey": "pqia91ma19a5s61cv6a81va65sdf19v8a65a1a5s61cv6a81va65sdf19v8a65a1"}
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例