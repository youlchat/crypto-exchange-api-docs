[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 一周交易时段

## 接口描述 ​

从查询时间的前一日起算、返回为期一周的传统金融合约标的资产的交易时段信息，覆盖美国股票市场和商品市场。美股市场的时段类型包括 "PRE_MARKET"、"REGULAR"、"AFTER_MARKET"、"OVERNIGHT" 和 "NO_TRADING"；商品市场的时段类型包括 "REGULAR" 和 "NO_TRADING"。

## HTTP请求 ​

GET /fapi/v1/tradingSchedule

## 请求权重 ​

5

## 请求参数 ​

NONE

## 响应示例 ​

```codeBlockLines_aHhF
{  "updateTime": 1761286643918,  "marketSchedules": {    "EQUITY": {      "sessions": [        {          "startTime": 1761177600000,          "endTime": 1761206400000,          "type": "OVERNIGHT"        },        {          "startTime": 1761206400000,          "endTime": 1761226200000,          "type": "PRE_MARKET"        }       ]    },    "COMMODITY": {      "sessions": [        {          "startTime": 1761724800000,          "endTime": 1761744600000,          "type": "NO_TRADING"        },        {          "startTime": 1761744600000,          "endTime": 1761768000000,          "type": "REGULAR"        }      ]    }  }}
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例