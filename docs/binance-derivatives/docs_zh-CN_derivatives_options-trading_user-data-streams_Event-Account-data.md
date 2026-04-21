[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# Account 数据更新推送

## 事件描述 ​

账户更新事件的event type 固定为 ACCOUNT_UPDATE

- 当账户信息有变动时，会推送此事件： 仅当账户信息有变动时(包括资金、仓位发生变化)，才会推送此事件； 有仓位情况下每10s定期更新

## URL PATH ​

/private

## 事件类型 ​

ACCOUNT_UPDATE

## 更新速度 ​

50ms

## 响应示例 ​

```codeBlockLines_aHhF
{    "stream": "89ljxuL6jFTN3Ej85aYOqH2BYXQ7eeuNYcGm7ktV",    "data": {        "e": "ACCOUNT_UPDATE",        //事件类型        "E": 1762914568643,           //事件时间        "T": 1762914568619,           //交易时间        "eq": "10000371.61462086",    //账户USDT权益        "aeq": "10000475.51032086",   //账户调整权益        "b": "10000475.51032086",     //账户USDT余额        "m": "-103.89570000",         //仓位价值        "u": "16.10430000",           //未实现盈利        "i": "32354.38562539",        //初始保证金        "M": "6089.28766956"          //维持保证金    }}
```

 

- 事件描述
- URL PATH
- 事件类型
- 更新速度
- 响应示例