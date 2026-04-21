[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 全仓币种质押率 (MARKET_DATA)

## 接口描述 ​

全仓币种质押率

## HTTP请求 ​

GET /sapi/v1/margin/crossMarginCollateralRatio

## 请求权重 ​

100(IP)

## 请求参数 ​

None

## 响应示例 ​

```codeBlockLines_aHhF
[  {    "collaterals": [      {        "minUsdValue": "0",        "maxUsdValue": "13000000",        "discountRate": "1"      },      {        "minUsdValue": "13000000",        "maxUsdValue": "20000000",        "discountRate": "0.975"      },      {        "minUsdValue": "20000000",        "discountRate": "0"      }    ],    "assetNames": [      "BNX"    ]  },  {    "collaterals": [      {        "minUsdValue": "0",        "discountRate": "1"      }    ],    "assetNames": [      "BTC",      "BUSD",      "ETH",      "USDT"    ]  }]
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例