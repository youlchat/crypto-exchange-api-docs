[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 设置MMP规则

## 接口描述 ​

设置MMP参数。
做市商保护(Market Maker Protection) 是一种为期权做市商设计的保护机制，该机制能够防止做市商的订单在短时间大量成交。一旦某个账户在短时间内的总交易额超过了配置的限额，该账户的做市商保护将被触发。当做市商保护被触发时，账户现有的做市商保护订单（被标记为做市商保护的订单）将被撮合自动取消，而该账户新的做市商保护订单将在冻结期被拒绝。用户可以利用这段时间重新评估行情并修改报价。

## HTTP请求 ​

POST /eapi/v1/mmpSet

## 请求权重 ​

1

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| underlying | STRING | YES | 标的资产如BTCUSDT |
| windowTimeInMilliseconds | LONG | YES | MMP监控时间窗口（毫秒），在(0,5000]之间 |
| frozenTimeInMilliseconds | LONG | NO | MMP冻结时间（毫秒），设置为0后代表账号为冻结状态，需要手动重置 |
| qtyLimit | DECIMAL | NO | 数量限制 |
| deltaLimit | DECIMAL | NO | 净delta限制 |
| recvWindow | LONG | NO |  |
| timestamp | LONG | NO |  |

## 响应示例 ​

```codeBlockLines_aHhF
{    "underlyingId": 2,    "underlying": "BTCUSDT",    "windowTimeInMilliseconds": 3000,    "frozenTimeInMilliseconds": 300000,    "qtyLimit": "2",    "deltaLimit": "2.3",    "lastTriggerTime": 0}
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例