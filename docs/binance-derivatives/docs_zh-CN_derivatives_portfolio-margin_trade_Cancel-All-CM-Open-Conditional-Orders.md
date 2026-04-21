[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 取消全部CM条件单(TRADE)

## 接口描述 ​

取消全部CM条件单

## HTTP请求 ​

DELETE /papi/v1/cm/conditional/allOpenOrders

## 请求权重 ​

1

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| symbol | STRING | YES |  |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

## 响应示例 ​

```codeBlockLines_aHhF
{    "code": "200",     "msg": "The operation of cancel all conditional open order is done."}
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例