[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 撤销特定标的全部订单(TRADE)

## 接口描述 ​

撤销特定标的全部订单

## HTTP请求 ​

DELETE /eapi/v1/allOpenOrdersByUnderlying

## 请求权重 ​

1

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| underlying | STRING | YES | 标的资产如BTCUSDT |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

## 响应示例 ​

```codeBlockLines_aHhF
{    "code": 0,    "msg": "success",}
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例