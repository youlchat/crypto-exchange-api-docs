[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 杠杆账户订单事件

## 事件描述 ​

杠杆账户订单由 executionReport 事件推出

执行类型:

- NEW - 新订单已被引擎接受。
- CANCELED - 订单被用户取消。
- REPLACED - (保留字段，当前未使用)
- REJECTED - 新订单被拒绝 （这信息只会在撤消挂单再下单中发生，下新订单被拒绝但撤消挂单请求成功）。
- TRADE - 订单有新成交。
- EXPIRED - 订单已根据 Time In Force 参数的规则取消（e.g. 没有成交的 LIMIT FOK 订单或部分成交的 LIMIT IOC 订单）或者被交易所取消（e.g. 强平或维护期间取消的订单）。
- TRADE_PREVENTION - 订单因 STP 触发而过期。

## 事件类型 ​

executionReport

## 响应示例 ​

```codeBlockLines_aHhF
{  "e": "executionReport",        // 事件类型  "E": 1499405658658,            // 事件时间  "s": "ETHBTC",                 // 交易对  "c": "mUvoqJxFIILMdfAW5iGSOW", // clientOrderId  "S": "BUY",                    // 订单方向  "o": "LIMIT",                  // 订单类型  "f": "GTC",                    // 有效方式  "q": "1.00000000",             // 订单原始数量  "p": "0.10264410",             // 订单原始价格  "P": "0.00000000",             // 止盈止损单触发价格  "d": 4,                        // Trailing Delta; 这仅在追踪止损订单可见  "F": "0.00000000",             // 冰山订单数量; 这仅在冰山订单可见  "g": -1,                       // OCO订单 OrderListId  "C": "",                       // 原始订单自定义ID(原始订单，指撤单操作的对象。撤单本身被视为另一个订单); 这仅在撤单可见  "x": "NEW",                    // 本次事件的具体执行类型  "X": "NEW",                    // 订单的当前状态  "r": "NONE",                   // 订单被拒绝的原因  "i": 4293153,                  // orderId  "l": "0.00000000",             // 订单末次成交量  "z": "0.00000000",             // 订单累计已成交量  "L": "0.00000000",             // 订单末次成交价格  "n": "0",                      // 手续费数量  "N": null,                     // 手续费资产类别; 这仅在非零的手续费可见  "T": 1499405658657,            // 成交时间  "t": -1,                       // 成交ID  "v": 3,                        // 被阻止撮合交易的ID; 这仅在订单因 STP 触发而过期时可见  "I": 8641984,                  // updateId  "w": true,                     // 订单是否在订单簿上？  "m": false,                    // 该成交是作为挂单成交吗？  "O": 1499405658657,            // 订单创建时间  "Z": "0.00000000",             // 订单累计已成交金额  "Y": "0.00000000",             // 订单末次成交金额  "Q": "0.00000000",             // Quote Order Quantity; 这仅在订单中明确标明可见  "D": 1668680518494,            // Trailing Time; 这仅在追踪止损订单被激活后可见  "j": 1,                        // Strategy ID; 这仅在下单时提供了 strategyId 参数可见  "J": 1000000,                  // Strategy Type; 这仅在下单时提供了 strategyType 参数可见  "W": 1499405658657,            // Working Time; 订单被添加到 order book 的时间  "V": "NONE",                   // SelfTradePreventionMode  "u":1,                         // TradeGroupId; 这仅在账户属于交易组且订单因 STP 触发而过期时可见  "U":37,                        // CounterOrderId; 这仅在订单因 STP 触发而过期时可见  "A":"3.000000",                // Prevented Quantity; 这仅在订单因 STP 触发而过期时可见  "B":"3.000000",                // Last Prevented Quantity; 这仅在订单因 STP 触发而过期时可见  "Cs":"BTCUSDT",                // Counter Symbol; 这仅在订单因 STP 触发而过期时可见  "pl":"2.123456",               // Prevented Execution Quantity; 这仅在订单因 STP 触发而过期时可见  "pL":"0.10000001",             // Prevented Execution Price; 这仅在订单因 STP 触发而过期时可见  "pY":"0.21234562",             // Prevented Execution Quote Qty; 这仅在订单因 STP 触发而过期时可见  "eR":"INSUFFICIENT_LIQUIDITY"  // Expiry Reason; 这仅在订单过期时可见}
```

 

- 事件描述
- 事件类型
- 响应示例