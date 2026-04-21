[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 变换逐全仓模式 (TRADE)

## 接口描述 ​

变换用户在指定symbol合约上的保证金模式：逐仓或全仓。

## HTTP请求 ​

POST /fapi/v1/marginType

## 请求权重 ​

1

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| symbol | STRING | YES | 交易对 |
| marginType | ENUM | YES | 保证金模式 ISOLATED(逐仓), CROSSED(全仓) |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

## 响应示例 ​

```codeBlockLines_aHhF
{	"code": 200,	"msg": "success"}
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例