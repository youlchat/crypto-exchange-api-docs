[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 历史行权记录

## 接口描述 ​

查询行权记录

- REALISTIC_VALUE_STRICKEN 行权
- EXTRINSIC_VALUE_EXPIRED 未行权

## HTTP请求 ​

GET /eapi/v1/exerciseHistory

## 请求权重 ​

3

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| underlying | STRING | NO | 标的资产如BTCUSDT |
| startTime | LONG | NO | 开始时间 |
| endTime | LONG | NO | 结束时间 |
| limit | INT | NO | 默认值:100 最大值:100. |

## 响应示例 ​

```codeBlockLines_aHhF
[  {     "symbol": "BTC-220121-60000-P",            // 交易对      "strikePrice": "60000",                    // 行权价    "realStrikePrice": "38844.69652571",       // 行权结算价格    "expiryDate": 1642752000000,               // 行权时间    "strikeResult": "REALISTIC_VALUE_STRICKEN" // 行权结果  }]
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例