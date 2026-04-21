[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# UM撤销条件订单 (TRADE)

## 接口描述 ​

撤销条件订单

## HTTP请求 ​

DELETE /papi/v1/um/algo/order

## 请求权重 ​

1

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| algoId | LONG | NO | 系统订单号 |
| clientAlgoId | STRING | NO | 用户自定义的订单号 |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

> - algoId 与 clientAlgoId 必须至少发送一个

## 响应示例 ​

```codeBlockLines_aHhF
{   "algoId": 2146760,   "clientAlgoId": "6B2I9XVcJpCjqPAJ4YoFX7",   "code": "200",   "msg": "success"}
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例