[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 特定资产资金归集(TRADE)

## API Description ​

特定资产账户资金归集，从合约账户划转到杠杆账户

## HTTP Request ​

POST /papi/v1/asset-collection

## 请求权重(IP) ​

30

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| asset | STRING | YES |  |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

> - 本接口不支持划转BNB资产

## 响应示例 ​

```codeBlockLines_aHhF
{    "msg": "success"}
```

 

- API Description
- HTTP Request
- 请求权重(IP)
- 请求参数
- 响应示例