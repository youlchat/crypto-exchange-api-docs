[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 更改联合保证金模式(TRADE)

## 接口描述 ​

变换用户在 所有symbol 合约上的联合保证金模式：开启或关闭联合保证金模式。

## HTTP请求 ​

POST /fapi/v1/multiAssetsMargin

## 请求权重 ​

1

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| multiAssetsMargin | STRING | YES | "true": 联合保证金模式开启；"false": 联合保证金模式关闭 |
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