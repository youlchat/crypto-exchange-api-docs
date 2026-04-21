[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 按Symbol的最优挂单信息

## 数据流描述 ​

实时推送指定交易对最优挂单信息.

## URL PATH ​

/public

## Stream Name ​

<symbol>@bookTicker

## 更新速度 ​

实时

## 响应示例 ​

```codeBlockLines_aHhF
{        "e": "bookTicker",           // 事件类型        "u": 2472,                   // 更新ID        "s": "BTC-251226-110000-C",  // 交易对        "b": "5000.000",             // 买单最优挂单价格        "B": "0.2000",               // 买单最优挂单数量        "a": "5100.000",             // 卖单最优挂单价格        "A": "0.1000",               // 卖单最优挂单数量        "T": 1763041762942,          // 撮合时间        "E": 1763041762942           // 事件推送时间}
```

 

- 数据流描述
- URL PATH
- Stream Name
- 更新速度
- 响应示例