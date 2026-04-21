[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 更改UM持仓模式(TRADE)

## 接口描述 ​

变换用户在UM所有symbol合约上的持仓模式：双向持仓或单向持仓。

## HTTP请求 ​

POST /papi/v1/um/positionSide/dual

## 请求权重 ​

1

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| dualSidePosition | STRING | YES | "true": 双向持仓模式；"false": 单向持仓模式 |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

## 响应示例 ​

```codeBlockLines_aHhF
{    "code": 200,    "msg": "success"}
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例