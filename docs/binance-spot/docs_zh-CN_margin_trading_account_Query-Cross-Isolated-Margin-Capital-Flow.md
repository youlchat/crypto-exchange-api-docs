[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 查询全仓/逐仓资金流水 (USER_DATA)

## 接口描述 ​

查询全仓/逐仓资金流水

## HTTP请求 ​

GET /sapi/v1/margin/capital-flow

## 请求权重 ​

100(IP)

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| asset | STRING | NO |  |
| symbol | STRING | NO | 查询逐仓数据时必填 |
| type | STRING | NO |  |
| startTime | LONG | NO | 只支持查询最近90天的数据 |
| endTime | LONG | NO |  |
| fromId | LONG | NO | 如设置fromId, 将返回id > fromId的数据。否则将返回最新数据 |
| limit | LONG | NO | 每次返回的数据条数限制。默认 500; 最大 1000. |
| recvWindow | LONG | NO | 赋值不能大于 60000 |
| timestamp | LONG | YES |  |

- 只支持查询最近90天的数据
- startTime 和 endTime 的最大间隔为7天
- 如设置 fromId , 将返回 id > fromId 的数据。否则将返回最新订单。
- 查询逐仓数据，需要输入 symbol
- 支持的type: TRANSFER("Transfer", "转账") BORROW("Borrow", "借款") REPAY("Repay", "还款") BUY_INCOME("Buy-Trading Income", "买单-交易收入") BUY_EXPENSE("Buy-Trading Expense", "买单-交易支出") SELL_INCOME("Sell-Trading Income", "卖单-交易收入") SELL_EXPENSE("Sell-Trading Expense", "卖单-交易支出") TRADING_COMMISSION("Trading Commission", "交易手续费") BUY_LIQUIDATION("Buy by Liquidation", "强平买入") SELL_LIQUIDATION("Sell by Liquidation", "强平卖出") REPAY_LIQUIDATION("Repay by Liquidation", "强平还款") OTHER_LIQUIDATION("Other Liquidation", "其他强平") LIQUIDATION_FEE("Liquidation Fee", "强平清算费用") SMALL_BALANCE_CONVERT("Small Balance Convert", "小额兑换") COMMISSION_RETURN("Commission Return", "手续费返还") SMALL_CONVERT("Small Convert", "强平小额转换")

## 响应示例 ​

```codeBlockLines_aHhF
[  {     "id": 123456,    "tranId": 123123,    "timestamp": 1691116657000,    "asset": "USDT",    "symbol": "BTCUSDT",    "type": "BORROW",    "amount": "101"  },  {    "id": 123457,    "tranId": 123124,    "timestamp": 1691116658000,    "asset": "BTC",    "symbol": "BTCUSDT",    "type": "REPAY",    "amount": "10"  }]
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例