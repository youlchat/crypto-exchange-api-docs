[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 更改CM持仓模式(TRADE)

## 接口描述 ​

变换用户在 CM 所有 symbol 合约上的持仓模式：双向持仓或单向持仓。

## HTTP请求 ​

POST /papi/v1/cm/positionSide/dual

注意：

- CM 的 dualSidePosition 必须与 UM 保持一致。如果 CM 的 dualSidePosition 已经与 UM 相同，则修改会被拒绝并返回错误： "The operation is rejected because the CM dual-side is not allowed to be different from UM dual-side."

## 响应示例 ​

```codeBlockLines_aHhF
{    "code": 200,    "msg": "success"}
```

 

## 请求权重 ​

1

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| dualSidePosition | STRING | YES | "true": 双向持仓模式；"false": 单向持仓模式 |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

- 接口描述
- HTTP请求
- 响应示例
- 请求权重
- 请求参数