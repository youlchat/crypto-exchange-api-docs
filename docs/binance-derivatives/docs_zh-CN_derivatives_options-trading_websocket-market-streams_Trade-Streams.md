[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 最新交易

## 数据流描述 ​

交易流推出特定交易对或特定标的资产的最新成交信息。如 btcusdt@optionTrade

## URL PATH ​

/public

## Stream Name ​

<symbol>@optionTrade or <underlying>@optionTrade

## 更新速度 ​

50ms

## 响应示例 ​

```codeBlockLines_aHhF
{    "e": "trade",                  // 事件类型      "E": 1762856064204,            // 事件时间       "T": 1762856064203,            // trade completed time        "s": "BTC-251123-126000-C",    // 交易对      "t": 4,                        // 交易ID       "p": "1300.000",               // 交易价格       "q": "0.1000",                 // 交易数量       "X": "MARKET",                 // 交易类型，"MARKET" 代表订单薄交易, "BLOCK"代表大宗交易    "S": "BUY",                    // 方向       "m": false                     // 买方是否是做市方。如true，则此次成交是一个主动卖出单，否则是一个主动买入单。}
```

 

- 数据流描述
- URL PATH
- Stream Name
- 更新速度
- 响应示例