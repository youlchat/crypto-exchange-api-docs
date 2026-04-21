[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 获取UM BNB抵扣开关状态(USER_DATA)

## 接口描述 ​

查询用户 所有 symbol UM合约交易BNB抵扣开关状态(手续费抵扣开或关)

## HTTP请求 ​

GET /papi/v1/um/feeBurn

## 请求权重 ​

30

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

## 响应示例 ​

```codeBlockLines_aHhF
{	"feeBurn": true // "true": 手续费抵扣开; "false": 手续费抵扣关}
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例