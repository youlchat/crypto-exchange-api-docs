[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 新增交易对信息推送

## 数据流描述 ​

新增交易对推送。

## URL PATH ​

/market

## Stream Name ​

!optionSymbol

## 更新速度 ​

50ms

## 响应示例 ​

```codeBlockLines_aHhF
{    "e":"optionSymbol",             // 事件类型       "E":1669356423908,              // 事件时间      "s":"BTC-250926-140000-C",      // 交易对    "ps":"BTCUSDT",                 // 标的资产     "qa":"USDT",                    // 计价资产      "d":"CALL",                     // 期权类型    "sp":"21000",                   // 行权价格    "dt":4133404800000,             // 行权时间     "u":1,                          // 一张合约代表的标的数量    "ot":1569398400000,             // 上币时间    "cs":"TRADING"                  // 合约状态}
```

 

- 数据流描述
- URL PATH
- Stream Name
- 更新速度
- 响应示例