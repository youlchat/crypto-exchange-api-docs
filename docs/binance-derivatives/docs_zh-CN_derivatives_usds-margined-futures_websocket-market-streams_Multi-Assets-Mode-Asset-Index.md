[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 多资产模式资产汇率指数

## 数据流描述 ​

多资产模式资产价格指数

## URL PATH ​

/market

## Stream Name ​

!assetIndex@arr OR <assetSymbol>@assetIndex

## 更新速度 ​

1s

## 响应示例 ​

```codeBlockLines_aHhF
[    {      "e":"assetIndexUpdate",      "E":1686749230000,      "s":"ADAUSD",         // asset index symbol      "i":"0.27462452",     // 指数价格      "b":"0.10000000",     // bid估值折扣      "a":"0.10000000",     // ask估值折扣      "B":"0.24716207",     // bid价格      "A":"0.30208698",     // ask价格      "q":"0.05000000",     // 自动兑换bid估值折扣      "g":"0.05000000",     // 自动兑换ask估值折扣      "Q":"0.26089330",     // 自动兑换bid价格      "G":"0.28835575"      // 自动兑换ask价格    },    {      "e":"assetIndexUpdate",      "E":1686749230000,      "s":"USDTUSD",      "i":"0.99987691",      "b":"0.00010000",      "a":"0.00010000",      "B":"0.99977692",      "A":"0.99997689",      "q":"0.00010000",      "g":"0.00010000",      "Q":"0.99977692",      "G":"0.99997689"    }]
```

 

- 数据流描述
- URL PATH
- Stream Name
- 更新速度
- 响应示例