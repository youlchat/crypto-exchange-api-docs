[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 接受报价(TRADE)

## 接口描述 ​

通过 quote ID 来接受报价。

## HTTP请求 ​

POST /fapi/v1/convert/acceptQuote

## 请求权重 ​

200(IP)

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| quoteId | STRING | YES |  |
| recvWindow | LONG | NO | 此值不能大于 60000 |
| timestamp | LONG | YES |  |

## 响应示例 ​

```codeBlockLines_aHhF
{  "orderId":"933256278426274426",  "createTime":1623381330472,  "orderStatus":"PROCESS" //PROCESS/ACCEPT_SUCCESS/SUCCESS/FAIL}
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例