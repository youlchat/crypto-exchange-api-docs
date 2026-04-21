[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 查询资金费率信息

## 接口描述 ​

查询资金费率信息，接口仅返回FundingRateCap/FundingRateFloor/fundingIntervalHours被特殊调整过的交易对

## HTTP请求 ​

GET /dapi/v1/fundingInfo

## 响应示例 ​

```codeBlockLines_aHhF
[    {        "symbol": "BTCUSD_PERP",        "adjustedFundingRateCap": "0.02500000",        "adjustedFundingRateFloor": "-0.02500000",        "fundingIntervalHours": 8,        "disclaimer": false   // ignore    }]
```

 

- 接口描述
- HTTP请求
- 响应示例