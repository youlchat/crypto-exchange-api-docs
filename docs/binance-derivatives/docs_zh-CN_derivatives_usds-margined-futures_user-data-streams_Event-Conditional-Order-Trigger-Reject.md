[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 条件订单(TP/SL)触发后拒绝更新推送

## 事件描述 ​

CONDITIONAL_ORDER_TRIGGER_REJECT 在止盈止损单触发后被拒绝时推送

## URL PATH ​

/private

## 事件类型 ​

CONDITIONAL_ORDER_TRIGGER_REJECT

## 响应示例 ​

```codeBlockLines_aHhF
{    "e":"CONDITIONAL_ORDER_TRIGGER_REJECT",      // 事件类型    "E":1685517224945,      // 事件时间    "T":1685517224955,      // 撮合时间    "or":{      "s":"ETHUSDT",      // 交易对      "i":155618472834,      // 订单号      "r":"Due to the order could not be filled immediately, the FOK order has been rejected. The order will not be recorded in the order history",      // 拒绝原因     }}
```

 

- 事件描述
- URL PATH
- 事件类型
- 响应示例