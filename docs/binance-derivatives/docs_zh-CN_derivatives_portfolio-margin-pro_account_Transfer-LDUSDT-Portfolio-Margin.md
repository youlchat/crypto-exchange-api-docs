[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 统一账户转入LDUSDT/RWUSD资产(TRADE)

## 接口描述 ​

LDUSDT/RWUSD转入，支持所有的统一账户类型

## HTTP请求 ​

POST /sapi/v1/portfolio/earn-asset-transfer

## 请求权重(UID) ​

1500

## 请求参数 ​

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| asset | STRING | YES | 支持 LDUSDT 和 RWUSD |
| transferType | STRING | YES | EARN_TO_FUTURE / FUTURE_TO_EARN |
| amount | DECIMAL | YES |  |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

## 响应示例 ​

```codeBlockLines_aHhF
{  "msg":"success"}
```

 

- 接口描述
- HTTP请求
- 请求权重(UID)
- 请求参数
- 响应示例