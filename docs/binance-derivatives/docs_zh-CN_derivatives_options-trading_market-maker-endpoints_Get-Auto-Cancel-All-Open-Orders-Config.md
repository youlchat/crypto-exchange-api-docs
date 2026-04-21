[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 获得倒计时自动取消所有订单配置 (TRADE)

## 接口描述 ​

本接口用于获得倒计时自动取消所有订单配置。接口仅返回有效的自动取消参数，如果标的资产的 countdownTime 设置为0，该标的资产对应的参数不会被返回。

## HTTP请求 ​

GET /eapi/v1/countdownCancelAll

## 请求权重 ​

1

## 请求参数 ​

| 名称 | 类型 | 是否必须 | 描述 |
| --- | --- | --- | --- |
| underlying | STRING | NO | 期权标的资产， 如BTCUSDT |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

> - 当countdownTime = 0时倒计时取消所有订单功能关闭

## 响应示例 ​

```codeBlockLines_aHhF
{  "underlying": "ETHUSDT",  "countdownTime": 100000}
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例