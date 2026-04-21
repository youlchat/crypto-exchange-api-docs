[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 交易对信息信息流

## 数据流描述 ​

Symbol状态更改时推送（上架/下架/bracket调整）; bks 仅在bracket调整时推出。

## Stream Name ​

!contractInfo

## 更新速度 ​

实时

## 响应示例 ​

```codeBlockLines_aHhF
{    "e":"contractInfo",      // 事件类型    "E":1669647330375,       // 事件时间    "s":"APTUSD_PERP",       // 交易对    "ps":"APTUSD",           // 交易对标的    "ct":"PERPETUAL",        // 合约类型    "dt":4133404800000,      // 结算时间    "ot":1666594800000,      // 上架时间    "cs":"TRADING",          // 交易对状态    "bks":[        {            "bs":1,          // 层级            "bnf":0,         // 该层对应的名义价值下限            "bnc":500000,    // 该层对应的名义价值上限            "mmr":0.0065,    // 该层对应的维持保证金率            "cf":0.0,        // 速算数            "mi":51,         // 该层杠杆下界            "ma":75          // 该层杠杆上界        },        {            "bs":2,            "bnf":5000,            "bnc":25000,            "mmr":0.025,            "cf":75,            "mi":11,            "ma":20        }    ]}
```

 

- 数据流描述
- Stream Name
- 更新速度
- 响应示例