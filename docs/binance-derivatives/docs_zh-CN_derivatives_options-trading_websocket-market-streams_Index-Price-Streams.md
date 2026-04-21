[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 指数价格

## 数据流描述 ​

标的资产指数价格(如ETHUSDT).

## URL PATH ​

/market

## Stream Name ​

!index@arr

## 更新速度 ​

1000ms

## 响应示例 ​

```codeBlockLines_aHhF
[    {        "e":"indexPrice",        "E":1763092572229,        "s":"ETHUSDT",        "p":"3224.51976744"    },    {        "e": "indexPrice",     // event type        "E": 1763092572229,    // time        "s": "BTCUSDT",        // underlying symbol        "p": "99102.32326087"  // index price    }]
```

 

- 数据流描述
- URL PATH
- Stream Name
- 更新速度
- 响应示例