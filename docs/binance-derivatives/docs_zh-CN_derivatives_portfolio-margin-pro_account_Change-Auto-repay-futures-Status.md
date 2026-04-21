[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 更改自动清还合约负余额模式(TRADE)

## 接口描述 ​

更改自动支付合约负余额模式

## HTTP请求 ​

POST /sapi/v1/portfolio/repay-futures-switch

## 请求权重(IP) ​

1500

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
- HTTP请求
- 请求权重(IP)
- 请求参数
- 响应示例