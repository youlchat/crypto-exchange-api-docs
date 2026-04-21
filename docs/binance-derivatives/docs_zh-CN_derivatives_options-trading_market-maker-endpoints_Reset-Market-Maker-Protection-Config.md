[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 重置MMP状态

## 接口描述 ​

MMP冻结后重置MMP，重新开启MMP下单

## HTTP请求 ​

POST /eapi/v1/mmpReset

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
- 请求参数
- 响应示例