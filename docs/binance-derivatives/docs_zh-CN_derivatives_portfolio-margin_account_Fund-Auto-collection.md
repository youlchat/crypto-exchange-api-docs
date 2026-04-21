[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 统一账户资金归集(TRADE)

## 接口描述 ​

资金归集到统一账户钱包

## HTTP请求 ​

POST /papi/v1/auto-collection

## 请求权重 ​

750

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| recvWindow | LONG | NO | 赋值不能超过 60000 |
| timestamp | LONG | YES |  |

> - BNB资产不会归集
> - 滚动每小时仅能调用500次

## 响应示例 ​

```codeBlockLines_aHhF
{    "msg": "success"}
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例