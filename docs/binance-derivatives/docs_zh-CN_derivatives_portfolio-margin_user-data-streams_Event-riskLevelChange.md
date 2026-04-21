[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 账户风险状态变动

## 事件描述 ​

- 当用户持仓风险过高，会推送此消息。
- 此消息仅作为风险指导信息，不建议用于投资策略。
- RISK_LEVEL_CHANGE 包含如下事件： MARGIN_CALL , REDUCE_ONLY , FORCE_LIQUIDATION
- 在大波动市场行情下,不排除此消息发出的同时用户仓位已被强平的可能。

## 事件类型 ​

RISK_LEVEL_CHANGE

## 响应示例 ​

```codeBlockLines_aHhF
{    "e":"riskLevelChange",  // 事件类型    "E":1587727187525,      // 事件时间    "u":"1.99999999",       // uniMMR    "s":"MARGIN_CALL",      //MARGIN_CALL, REDUCE_ONLY, FORCE_LIQUIDATION    "eq":"30.23416728",     // 账号美元保证金    "ae":"30.23416728",     // actual equity without collateral rate in USD value    "m":"15.11708371"       // 美元计价维持保证金}
```

 

- 事件描述
- 事件类型
- 响应示例