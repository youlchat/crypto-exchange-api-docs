[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 下单 (TRADE)

## 接口描述 ​

下单

## 方式 ​

order.place

## 请求 ​

order.place

```codeBlockLines_aHhF
{  "id": "60fa4366-f96e-42fe-a82b-f819952c6db4",  "method": "order.place",  "params": {    "apiKey": "",    "price": "50000",    "quantity": 1,    "side": "BUY",    "symbol": "BTCUSD_PERP",    "timeInForce": "GTC",    "timestamp": 1728413737111,    "type": "LIMIT",    "signature": "0f04368b2d22aafd0ggc8809ea34297eff602272917b5f01267db4efbc1c9422"	}}
```

 

## 请求权重 ​

0

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| symbol | STRING | YES | 交易对 |
| side | ENUM | YES | 买卖方向 SELL , BUY |
| positionSide | ENUM | NO | 持仓方向，单向持仓模式下非必填，默认且仅可填 BOTH ;在双向持仓模式下必填,且仅可选择 LONG 或 SHORT |
| type | ENUM | YES | 订单类型 LIMIT , MARKET , STOP , TAKE_PROFIT , STOP_MARKET , TAKE_PROFIT_MARKET , TRAILING_STOP_MARKET |
| timeInForce | ENUM | NO | 有效方法 |
| quantity | DECIMAL | NO | 下单数量,使用 closePosition 不支持此参数。 |
| reduceOnly | STRING | NO | true , false ; 非双开模式下默认 false ；双开模式下不接受此参数； 使用 closePosition 不支持此参数。 |
| price | DECIMAL | NO | 委托价格 |
| newClientOrderId | STRING | NO | 用户自定义的订单号，不可以重复出现在挂单中。如空缺系统会自动赋值。必须满足正则规则 ^[\.A-Z\:/a-z0-9_-]{1,36}$ |
| stopPrice | DECIMAL | NO | 触发价, 仅 STOP , STOP_MARKET , TAKE_PROFIT , TAKE_PROFIT_MARKET 需要此参数 |
| closePosition | STRING | NO | true , false ；触发后全部平仓，仅支持 STOP_MARKET 和 TAKE_PROFIT_MARKET ；不与 quantity 合用；自带只平仓效果，不与 reduceOnly 合用 |
| activationPrice | DECIMAL | NO | 追踪止损激活价格，仅 TRAILING_STOP_MARKET 需要此参数, 默认为下单当前市场价格(支持不同 workingType ) |
| callbackRate | DECIMAL | NO | 追踪止损回调比例，可取值范围[0.1, 10],其中 1代表1% ,仅 TRAILING_STOP_MARKET 需要此参数 |
| workingType | ENUM | NO | stopPrice 触发类型: MARK_PRICE (标记价格), CONTRACT_PRICE (合约最新价). 默认 CONTRACT_PRICE |
| priceProtect | ENUM | NO | 条件单触发保护："TRUE","FALSE", 默认"FALSE". 仅 STOP , STOP_MARKET , TAKE_PROFIT , TAKE_PROFIT_MARKET 需要此参数 |
| newOrderRespType | ENUM | NO | "ACK", "RESULT", 默认 "ACK" |
| priceMatch | ENUM | NO | OPPONENT / OPPONENT_5 / OPPONENT_10 / OPPONENT_20 / QUEUE / QUEUE_5 / QUEUE_10 / QUEUE_20 ；不能与price同时传 |
| selfTradePreventionMode | ENUM | NO | NONE / EXPIRE_TAKER / EXPIRE_MAKER / EXPIRE_BOTH ； 默认 NONE |
| recvWindow | INT | NO |  |
| timestamp | INT | YES |  |

根据 order type 的不同,某些参数强制要求,具体如下:

| Type | 强制要求的参数 |
| --- | --- |
| LIMIT | timeInForce , quantity , price |
| MARKET | quantity |
| STOP/TAKE_PROFIT | quantity , price , stopPrice |
| STOP_MARKET/TAKE_PROFIT_MARKET | stopPrice |
| TRAILING_STOP_MARKET | callbackRate |

- 条件单的触发必须: 如果订单参数 priceProtect 为true: 达到触发价时， MARK_PRICE (标记价格)与 CONTRACT_PRICE (合约最新价)之间的价差不能超过改symbol触发保护阈值 触发保护阈值请参考接口 GET /dapi/v1/exchangeInfo 返回内容相应symbol中"triggerProtect"字段
- STOP , STOP_MARKET 止损单: 买入: 最新合约价格/标记价格高于等于触发价stopPrice 卖出: 最新合约价格/标记价格低于等于触发价stopPrice
- TAKE_PROFIT , TAKE_PROFIT_MARKET 止盈单: 买入: 最新合约价格/标记价格低于等于触发价 stopPrice 卖出: 最新合约价格/标记价格高于等于触发价 stopPrice
- TRAILING_STOP_MARKET 跟踪止损单: * 买入: 当合约价格/标记价格区间最低价格低于激活价格 activationPrice ,且最新合约价格/标记价高于等于最低价设定回调幅度。 * 卖出: 当合约价格/标记价格区间最高价格高于激活价格 activationPrice ,且最新合约价格/标记价低于等于最高价设定回调幅度。
- TRAILING_STOP_MARKET 跟踪止损单如果遇到报错 {"code": -2021, "msg": "Order would immediately trigger."} 表示订单不满足以下条件: 买入: 指定的 activationPrice 必须小于 latest price 卖出: 指定的 activationPrice 必须大于 latest price
- newOrderRespType 如果传 RESULT : MARKET 订单将直接返回成交结果； 配合使用特殊 timeInForce 的 LIMIT 订单将直接返回成交或过期拒绝结果。
- STOP_MARKET , TAKE_PROFIT_MARKET 配合 closePosition = true : 条件单触发依照上述条件单触发逻辑 条件触发后,平掉当时持有所有多头仓位(若为卖单)或当时持有所有空头仓位(若为买单) 不支持 quantity 参数 自带只平仓属性,不支持 reduceOnly 参数 双开模式下, LONG 方向上不支持 BUY ; SHORT 方向上不支持SELL selfTradePreventionMode 仅在 timeInForce 为 IOC 或 GTC 时生效.

## 响应示例 ​

```codeBlockLines_aHhF
{  "id": "60fa4366-f96e-42fe-a82b-f819952c6db4",  "status": 200,  "result": {      "orderId": 333245211,      "symbol": "BTCUSD_PERP",      "pair": "BTCUSD",      "status": "NEW",      "clientOrderId": "5SztZiGFAxgAqw4J9EN9fA",      "price": "50000",      "avgPrice": "0.00",      "origQty": "1",      "executedQty": "0",      "cumQty": "0",      "cumBase": "0",      "timeInForce": "GTC",      "type": "LIMIT",      "reduceOnly": false,      "closePosition": false,      "side": "BUY",      "positionSide": "BOTH",      "stopPrice": "0",      "workingType": "CONTRACT_PRICE",      "priceProtect": false,      "origType": "LIMIT",      "updateTime": 1728413795125  },  "rateLimits": [      {          "rateLimitType": "REQUEST_WEIGHT",          "interval": "MINUTE",          "intervalNum": 1,          "limit": 2400,          "count": 6      },      {          "rateLimitType": "ORDERS",          "interval": "MINUTE",          "intervalNum": 1,          "limit": 1200,          "count": 1      }  ]}
```

 

- 接口描述
- 方式
- 请求
- 请求权重
- 请求参数
- 响应示例