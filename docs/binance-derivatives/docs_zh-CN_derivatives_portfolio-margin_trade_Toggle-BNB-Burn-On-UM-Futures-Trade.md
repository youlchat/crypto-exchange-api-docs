[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# UM合约交易BNB抵扣开关(TRADE)

## 接口描述 ​

改变用户 所有 symbol UM合约交易BNB抵扣开关(手续费抵扣开或关)

## HTTP请求 ​

POST /papi/v1/um/feeBurn

## 请求权重 ​

1

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| feeBurn | STRING | YES | "true": 手续费抵扣开; "false": 手续费抵扣关 |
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