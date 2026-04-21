[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 资金归集(USER_DATA)

账户资金归集，将除BNB外资产从合约账户划转到杠杆账户

## HTTP请求 ​

POST /sapi/v1/portfolio/auto-collection

## 请求权重(IP) ​

1500

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

> - 本接口不会划转BNB资产
> - 本接口每小时仅能被调用500次（滚动计算）

## 响应示例 ​

```codeBlockLines_aHhF
{    "msg": "success"}
```

 

- HTTP请求
- 请求权重(IP)
- 请求参数
- 响应示例