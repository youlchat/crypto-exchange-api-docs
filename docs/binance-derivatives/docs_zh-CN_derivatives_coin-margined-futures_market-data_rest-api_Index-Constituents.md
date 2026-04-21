[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 查询指数价格成分

## 接口描述 ​

查询指数价格成分

## HTTP请求 ​

GET /dapi/v1/constituents

## 请求权重 ​

1

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| symbol | STRING | YES | 交易对 |

## 响应示例 ​

```codeBlockLines_aHhF
{    "symbol": "BTCUSD",    "time": 1697422647853,    "constituents": [        {            "exchange": "bitstamp",            "symbol": "btcusd"        },        {            "exchange": "coinbase",            "symbol": "BTC-USD"        },        {            "exchange": "kraken",            "symbol": "XBT/USD"        },        {            "exchange": "binance_cross",            "symbol": "BTCUSDC*index(USDCUSD)"        }    ]}
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例