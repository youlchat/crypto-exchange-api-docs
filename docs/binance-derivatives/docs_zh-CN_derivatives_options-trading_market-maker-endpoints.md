[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 获取MMP规则

## 接口描述 ​

获取MMP参数

## HTTP请求 ​

GET /eapi/v1/mmp

## 请求权重 ​

1

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| underlying | STRING | YES | 标的资产如BTCUSDT |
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