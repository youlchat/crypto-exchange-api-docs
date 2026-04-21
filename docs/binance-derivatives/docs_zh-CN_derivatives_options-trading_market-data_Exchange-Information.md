[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 获取交易规则和交易对

## 接口描述 ​

获取交易规则和交易对

## HTTP请求 ​

GET /eapi/v1/exchangeInfo

## 请求权重 ​

1

## 请求参数 ​

NONE

## 响应示例 ​

```codeBlockLines_aHhF
{  "timezone": "UTC",                    // 服务器时区  "serverTime": 1592387337630,          // 请忽略。如果需要获取当前系统时间，请查询接口 “GET /eapi/v1/time”  "optionContracts": [                  // 期权合约底层资产信息    {      "baseAsset": "BTC",               // 标的资产      "quoteAsset": "USDT",             // 报价资产      "underlying": "BTCUSDT",          // 期权合约底层资产      "settleAsset": "USDT"             // 结算资产    }  ],  "optionAssets": [                     // 期权系统支持资产    {      "name": "USDT"                    // 资产名    }  ],  "optionSymbols": [                    // 期权交易对信息    {        "expiryDate": 1660521600000,    // 到期时间        "filters": [            {                "filterType": "PRICE_FILTER",                "minPrice": "0.02",                "maxPrice": "80000.01",                "tickSize": "0.01"            },            {                "filterType": "LOT_SIZE",                "minQty": "0.01",                "maxQty": "100",                "stepSize": "0.01"            }        ],        "symbol": "BTC-220815-50000-C",   // 交易对        "side": "CALL",                   // 期权方向        "strikePrice": "50000",           // 行权价        "underlying": "BTCUSDT",          // 合约底层资产        "unit": 1,                        // 合约单位, 单一合约代表的底层资产数量         "liquidationFeeRate": "0.0019000",// 爆仓手续费        "minQty": "0.01",                 // 最小下单数量        "maxQty": "100",                  // 最大下单数量        "initialMargin": "0.15",          // 初始保证金率        "maintenanceMargin": "0.075",     // 维持保证金率        "minInitialMargin": "0.1",        // 最低初始保证金率        "minMaintenanceMargin": "0.05",   // 最低维持保证金率        "priceScale": 2,                  // 价格精度        "quantityScale": 2,               // 数量精度         "quoteAsset": "USDT",             // 报价资产        "status": "TRADING"     },  ],  "rateLimits": [    {        "rateLimitType": "REQUEST_WEIGHT",        "interval": "MINUTE",        "intervalNum": 1,        "limit": 2400    },    {        "rateLimitType": "ORDERS",        "interval": "MINUTE",        "intervalNum": 1,        "limit": 1200    },    {        "rateLimitType": "ORDERS",        "interval": "SECOND",        "intervalNum": 10,        "limit": 300    }  ]}
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例