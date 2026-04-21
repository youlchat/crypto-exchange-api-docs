[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 发送获取报价请求(USER_DATA)

## 接口描述 ​

对所需的币对发送获取报价请求

## HTTP请求 ​

POST /fapi/v1/convert/getQuote

## 请求权重 ​

50(IP) 每小时360次，每天500次

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| fromAsset | STRING | YES |  |
| toAsset | STRING | YES |  |
| fromAmount | DECIMAL | EITHER | 这是成交后将被扣除的金额 |
| toAmount | DECIMAL | EITHER | 这是成交后将会获得的金额 |
| validTime | ENUM | NO | 可以支持10s，默认值为10s |
| recvWindow | LONG | NO | 此值不能大于 60000 |
| timestamp | LONG | YES |  |

> - 参数fromAmount或者toAmount只需要提供其中一个。
> - quoteId 仅在账户余额充足时返回。

## 响应示例 ​

```codeBlockLines_aHhF
{   "quoteId":"12415572564",   "ratio":"38163.7",   "inverseRatio":"0.0000262",   "validTimestamp":1623319461670,   "toAmount":"3816.37",   "fromAmount":"0.1"}
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例