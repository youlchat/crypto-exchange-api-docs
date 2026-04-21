[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 查询自动清还合约负余额模式(USER_DATA)

## 接口描述 ​

查询自动清还合约负余额模式

## HTTP请求 ​

GET /sapi/v1/portfolio/repay-futures-switch

## 请求权重(IP) ​

30

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

## 响应示例 ​

```codeBlockLines_aHhF
{    "autoRepay": true  //  `true`代表自动清还合约负余额; `false`代表关闭自动清还合约负余额}
```

 

- 接口描述
- HTTP请求
- 请求权重(IP)
- 请求参数
- 响应示例