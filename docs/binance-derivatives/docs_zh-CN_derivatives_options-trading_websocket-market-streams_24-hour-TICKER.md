[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 按交易对的Ticker

## 数据流描述 ​

按Symbol刷新的24小时ticker信息.

## URL PATH ​

/public

## Stream Name ​

<symbol>@optionTicker 或 <underlying>@optionTicker@<expiretionDate> 如btcusdt@optionTicker@251230

## 更新速度 ​

1000ms

## 响应示例 ​

```codeBlockLines_aHhF
{    "e": "24hrTicker",          // 事件类型    "E": 1764080707933,         // 事件时间    "s": "ETH-251226-3000-C",   // 交易对    "p":"20",                   // 价格变化                     "P": "0.00",                // 价格变化百分比    "w": "200.0000",            // 平均价格    "c": "200.0000",            // 最新价    "Q": "1.0000",              // 最新成交价格上的成交量    "o": "200.0000",            // 开盘价    "h": "200.0000",            // 最高价    "l": "200.0000",            // 最低价    "v": "9.0000",              // 成交量张数    "q": "1800.0000",           // 成交金额    "O": 1764051060000,         // 统计开始时间    "C": 1764080707933,         // 统计结束时间    "F": 1,                     // 24小时内第一笔成交交易ID    "L": 22,                    // 24小时内最后一笔成交交易ID    "n": 9                      // 24小时内成交数}
```

 

- 数据流描述
- URL PATH
- Stream Name
- 更新速度
- 响应示例