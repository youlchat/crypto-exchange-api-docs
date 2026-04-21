[跳到主要内容](#__docusaurus_skipToContent_fallback)

# 下单

- 普通用户:限速10次/秒，根据uid限频

### 描述 ​

- 单向持仓时，必须省略tradeSide参数；
- 单向持仓时，如果新的reduceOnly单size和现存的reduceOnly单size总和大于仓位size的情况下，会按当前reduceOnly单的创建顺序依次取消挂单，直至新的reduceOnly的size和现存的reduceOnly单的size总和小于等于仓位size。并且最新的reduceOnly单的请求响应不会包含 orderId ，可以通过在请求中添加 clientOid 查询订单详情或者获取当前委托接口查看 orderId 。
- 双向持仓时，开多规则为：side=buy,tradeSide=open；开空规则为：side=sell,tradeSide=open；平多规则为：side=buy,tradeSide=close；平空规则为：side=sell,tradeSide=close
- 双向持仓时，如果有限价平仓单占用仓位，此时再下的市价平仓单的数量与限价单平仓的数量超过仓位数量时，不会报仓位不足错误，也不会取消已占用仓位的限价单，而是会直接把限价单平仓的数量保留，平掉仓位数量减去限价单平仓的数量后的数量。例如：仓位数量100，限价单占用70，此时再下50数量的市价单平仓时不会报错仓位不足，也不会取消占用仓位的限价单执行市价单，而是会直接平掉30数量。
- 双向持仓时，若已有数量等于持仓的限价平仓单，新增平仓单会自动取消已占用仓位的限价单。
- 为确保带单操作顺利进行，使用新版交易专家的带单 API Key 下单时，请严格按照 交易专家可以带单的币对及参数 中的币对范围执行。超出公告列表的币对不支持带单下单
- API Broker返佣标识 :  需在HTTP Header请求头中添加如下代码块 "X-CHANNEL-API-CODE":"your-channel-api-code"

### HTTP请求 ​

- POST /api/v2/mix/order/place-order

请求示例

```codeBlockLines_M058
curl -X POST "https://api.bitget.com/api/v2/mix/order/place-order" \  -H "ACCESS-KEY:your apiKey" \  -H "ACCESS-SIGN:*" \  -H "ACCESS-PASSPHRASE:*" \  -H "ACCESS-TIMESTAMP:1659076670000" \  -H "locale:zh-CN" \  -H "Content-Type: application/json" \  -d '{ "symbol": "ETHUSDT", "productType": "USDT-FUTURES", "marginMode": "isolated", "marginCoin": "USDT", "size": "0.1", "price": "2000", "side": "sell", "tradeSide": "open", "orderType": "limit", "force": "gtc", "clientOid": "121211212122" }'
```

 

### 请求参数 ​

| 参数名 | 参数类型 | 是否必须 | 描述 |
| --- | --- | --- | --- |
| symbol | String | 是 | 交易对名称 如:"ETHUSDT" |
| productType | String | 是 | 产品类型  USDT-FUTURES U本位合约  COIN-FUTURES 币本位合约  USDC-FUTURES USDC合约 |
| marginMode | String | 是 | 仓位模式  isolated : 逐仓  crossed : 全仓 |
| marginCoin | String | 是 | 保证金币种(大写), 如:USDT |
| size | String | 是 | 下单数量(基础币)  数量小数位可以通过 获取合约信息 接口获取 |
| price | String | 否 | 下单价格。  orderType为 limit 时必填  价格小数位可以通过 获取合约信息 接口获取 |
| side | String | 是 | 交易方向  buy : 单向持仓时 代表买入， 双向持仓时 代表多头方向  sell : 单向持仓 时代表卖出， 双向持仓 时代表空头方向 |
| tradeSide | String | 否 | 交易类型(仅限双向持仓)  双向持仓模式下必填，单向持仓时不要填，否则会报错  open : 开仓  close : 平仓 |
| orderType | String | 是 | 订单类型  limit : 限价单，  market : 市价单 |
| force | String | 否 | 订单有效期  ioc : 无法立即成交的部分就撤销  fok : 无法全部立即成交就撤销  gtc : 普通订单, 订单会一直有效，直到被成交或者取消  post_only : 只做maker  "orderType"为 limit 限价单时必填，若省略则默认为 gtc |
| clientOid | String | 否 | 自定义订单id |
| reduceOnly | String | 否 | 只减仓(仅适用 单向持仓 模式下)  YES  NO (默认) |
| presetStopSurplusPrice | String | 否 | 预设止盈值  为空则默认不设止盈。 |
| presetStopLossPrice | String | 否 | 预设止损值  为空则默认不设止损。 |
| presetStopSurplusExecutePrice | String | 否 | 预设止盈执行价格 |
| presetStopLossExecutePrice | String | 否 | 预设止损执行价格 |
| stpMode | String | 否 | STP模式（自成交预防）  none ：不设置STP（默认值）  cancel_taker ：取消taker单  cancel_maker ：取消maker单  cancel_both ：两者都取消 |

返回示例

```codeBlockLines_M058
{    "code": "00000",    "msg": "success",    "requestTime": 1695806875837,    "data": {        "clientOid": "121211212122",        "orderId": "121211212122"    }}
```

 

### 返回参数 ​

| 返回字段 | 参数类型 | 字段说明 |
| --- | --- | --- |
| orderId | String | 订单id |
| clientOid | String | 自定义订单id |

### 您的阅读体验如何？

★

★

★

★

★

反馈建议