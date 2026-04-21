[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 查询CM持仓模式(USER_DATA)

## 接口描述 ​

查询用户目前在CM所有symbol合约上的持仓模式: 双向持仓或单向持仓。

## HTTP请求 ​

GET /papi/v1/cm/positionSide/dual

## 请求权重 ​

30

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

## 响应示例 ​

```codeBlockLines_aHhF
{    "dualSidePosition": true // "true": 双向持仓模式；"false": 单向持仓模式}
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例