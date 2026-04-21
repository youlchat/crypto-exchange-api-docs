[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 调整UM开仓杠杆(TRADE)

## 接口描述 ​

调整用户在指定UM symbol合约的开仓杠杆。不同持仓方向上使用相同杠杆倍数，共享允许的最大交易标的资产数量

## HTTP请求 ​

POST /papi/v1/um/leverage

## 请求权重 ​

1

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| symbol | STRING | YES |  |
| leverage | INT | YES | target initial leverage: int from 1 to 125 |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

## 响应示例 ​

```codeBlockLines_aHhF
{    "leverage": 21,    "maxNotionalValue": "1000000",    "symbol": "BTCUSDT"}
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例