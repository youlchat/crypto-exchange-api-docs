[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 查询订单状态(USER_DATA)

## 接口描述 ​

通过 order ID 来查询订单状态。

## HTTP请求 ​

GET /fapi/v1/convert/orderStatus

## 请求权重 ​

50(IP)

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| orderId | STRING | NO | orderId 和quoteId需要填其中一个 |
| quoteId | STRING | NO | orderId 和quoteId需要填其中一个 |

## 响应示例 ​

```codeBlockLines_aHhF
{  "orderId":933256278426274426,  "orderStatus":"SUCCESS",  "fromAsset":"BTC",  "fromAmount":"0.00054414",  "toAsset":"USDT",  "toAmount":"20",  "ratio":"36755",  "inverseRatio":"0.00002721",  "createTime":1623381330472}
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例