[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 追加保证金通知

## 事件描述 ​

- 每当账户风险等级发生变化时进行更新。以下是可能的状态： NORMAL REDUCE_ONLY
- 需要注意的是，风险等级变化仅适用于VIP和市场做市商用户帐户。如果VIP和某些市场做市商账户的保证金余额不足以满足其维持保证金义务，系统将自动将其风险等级更改为仅减少模式（REDUCE_ONLY）。一旦风险等级被设置为仅减少模式（REDUCE_ONLY），系统将在以下事件发生时重新评估风险等级： 资金转账 成交填充 期权到期

## URL PATH ​

/private

## 事件类型 ​

RISK_LEVEL_CHANGE

## 更新速度 ​

50ms

## 响应示例 ​

```codeBlockLines_aHhF
{    "e":"RISK_LEVEL_CHANGE", //事件类型      "E":1587727187525,       //事件时间    "s":"REDUCE_ONLY",       //风险等级    "mb":"1534.11708371",    //保证金余额    "mm":"254789.11708371"   //维持保证金}  
```

 

- 事件描述
- URL PATH
- 事件类型
- 更新速度
- 响应示例