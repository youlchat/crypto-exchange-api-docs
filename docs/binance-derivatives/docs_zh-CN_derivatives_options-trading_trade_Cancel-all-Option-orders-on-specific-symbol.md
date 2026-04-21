[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 撤销单交易对全部订单 (TRADE)

## 接口描述 ​

撤销单交易对全部订单

## HTTP请求 ​

DELETE /eapi/v1/allOpenOrders

## 请求权重 ​

5

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| symbol | STRING | YES | 交易对 |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

## 响应示例 ​

```codeBlockLines_aHhF
{  "code": "0",  "msg": "success"}
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例