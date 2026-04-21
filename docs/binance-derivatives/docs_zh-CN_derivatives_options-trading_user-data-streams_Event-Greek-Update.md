[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# Greek更新推送

## 事件描述 ​

GREEK_UPDATE 在仓位变动时或有仓位情况下每10s定期更新

## URL PATH ​

/private

## 事件类型 ​

GREEK_UPDATE

## 响应示例 ​

```codeBlockLines_aHhF
{        "e": "GREEK_UPDATE",        "E": 1762917544216,        "T": 1762917544216,        "G": [            {                "u": "BTCUSDT",                 "d": "-0.01304097",   //delta                "g": "-0.00000124",   //gamma                "t": "16.11648100",   //theta                 "v": "-3.83444011"    //vega            }        ]}
```

 

- 事件描述
- URL PATH
- 事件类型
- 响应示例