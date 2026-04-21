[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 更改自动清还合约负余额模式(TRADE)

## 接口描述 ​

更改自动支付合约负余额模式

## HTTP Request ​

POST /papi/v1/repay-futures-switch

## 请求权重(IP): ​

750

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| autoRepay | STRING | YES | 默认为 true ; false 代表关闭自动清还合约负余额 |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

## 响应示例 ​

```codeBlockLines_aHhF
{    "msg": "success"}
```

 

- 接口描述
- HTTP Request
- 请求权重(IP):
- 请求参数
- 响应示例