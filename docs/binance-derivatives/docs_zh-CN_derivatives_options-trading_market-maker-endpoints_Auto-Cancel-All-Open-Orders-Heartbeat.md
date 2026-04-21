[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 重置倒计时取消所有订单心跳 (TRADE)

## 接口描述 ​

本接口用户更新倒计时取消所有订单心跳。本接口需要作为心跳更新被频繁调用。将多个标的资产以list形式传入 underlyings 可以同时更新多个标的资产的心跳。

## HTTP请求 ​

POST /eapi/v1/countdownCancelAllHeartBeat

## 请求权重 ​

10

## 请求参数 ​

| 名称 | 类型 | 是否必须 | 描述 |
| --- | --- | --- | --- |
| underlyings | STRING | YES | 期权标的资产， 如BTCUSDT |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

> - 响应仅包含心跳已被更新的标的资产

## 响应示例 ​

```codeBlockLines_aHhF
{ "underlyings":["BTCUSDT","ETHUSDT"]}
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例