[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 交易对配置 (USER_DATA)

## 接口描述 ​

查询UM合约交易对上的基础配置

## HTTP请求 ​

GET /papi/v1/um/symbolConfig

## 请求权重 ​

5

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| symbol | STRING | NO | 交易对 |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

## 响应示例 ​

```codeBlockLines_aHhF
[  {  "symbol": "BTCUSDT",   "marginType": "CROSSED",  "isAutoAddMargin": "false",  "leverage": 21,  "maxNotionalValue": "1000000",  }]
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例