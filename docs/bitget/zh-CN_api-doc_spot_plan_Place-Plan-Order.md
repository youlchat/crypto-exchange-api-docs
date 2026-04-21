[跳到主要内容](#__docusaurus_skipToContent_fallback)

# 下单计划委托

限速规则 20次/1s (UID)

### 描述 ​

下单计划委托

- API Broker返佣标识 :  需在HTTP Header请求头中添加如下代码块 "X-CHANNEL-API-CODE":"your-channel-api-code"

### HTTP请求 ​

- POST /api/v2/spot/trade/place-plan-order

请求示例

```codeBlockLines_M058
curl -X POST "https://api.bitget.com/api/v2/spot/trade/place-plan-order" \   -H "ACCESS-KEY:*******" \   -H "ACCESS-SIGN:*" \   -H "ACCESS-PASSPHRASE:*" \   -H "ACCESS-TIMESTAMP:1659076670000" \   -H "locale:en-US" \   -H "Content-Type: application/json" \     -d '{"symbol": "TRXUSDT", "side": "buy", "triggerPrice": 0.041572, "executePrice": "0.041572", "size": 151, "triggerType": "market_price", "orderType": "limit","clientOid": "12345"}'
```

 

### 请求参数 ​

| 参数名 | 参数类型 | 是否必须 | 描述 |
| --- | --- | --- | --- |
| symbol | String | 是 | 交易对名称，如BTCUSDT |
| side | String | 是 | 方向  buy ：买入  sell ：卖出 |
| triggerPrice | String | 是 | 触发价格 |
| orderType | String | 是 | 订单类型  limit ：限价  market ：市价 |
| executePrice | String | 否 | 执行价格，orderType=limit时不能为空 |
| planType | String | 否 | 委托类型  amount ：数量委托(左币)  total ：交易额委托(右币)  默认值为amount数量委托 |
| size | String | 是 | 购买数量  planType=amount时, 计价单位是 base coin（左币）  planType=total时, 计价单位是 quote coin（右币） |
| triggerType | String | 是 | 触发类型  fill_price ：成交价格  mark_price ：标记价格 |
| clientOid | String | 否 | 客户自定义ID |
| stpMode | String | 否 | STP模式， default none  none 不设置STP  cancel_taker 取消taker单  cancel_maker 取消maker单  cancel_both 两者都取消 |

返回示例

```codeBlockLines_M058
{    "code": "00000",    "msg": "success",    "requestTime": 1668134576535,    "data": {        "orderId": "1",        "clientOid": "1"    }}
```

 

### 返回参数 ​

| 返回字段 | 参数类型 | 字段说明 |
| --- | --- | --- |
| orderId | String | 订单ID |
| clientOid | String | 客户自定义ID |

### 您的阅读体验如何？

★

★

★

★

★

反馈建议