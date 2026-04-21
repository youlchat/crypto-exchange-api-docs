[跳到主要内容](#__docusaurus_skipToContent_fallback)

# 撤单

限速规则: 10次/1s

### 描述 ​

### HTTP请求 ​

- POST /api/v2/mix/order/cancel-order

请求示例

```codeBlockLines_M058
curl -X POST "https://api.bitget.com/api/v2/mix/order/cancel-order" \  -H "ACCESS-KEY:your apiKey" \  -H "ACCESS-SIGN:*" \  -H "ACCESS-PASSPHRASE:*" \  -H "ACCESS-TIMESTAMP:1659076670000" \  -H "locale:zh-CN" \  -H "Content-Type: application/json" \  -d '{    "orderId": "1",    "symbol": "BTCUSDT",    "productType": "usdt-futures",    "marginCoin": "USDT"}'
```

 

### 请求参数 ​

| 参数名 | 参数类型 | 是否必须 | 描述 |
| --- | --- | --- | --- |
| symbol | String | 是 | 交易对 |
| productType | String | 是 | 产品类型  USDT-FUTURES U本位合约  COIN-FUTURES 币本位合约  USDC-FUTURES USDC合约 |
| marginCoin | String | 否 | 保证金币种 必须大写 |
| orderId | String | 否 | 订单id  orderId和clientOid必需提供一个。  若都存在则以orderId为准。 |
| clientOid | String | 否 | 自定义订单id  orderId和clientOid必需提供一个。  若都存在则以orderId为准。 |

返回示例

```codeBlockLines_M058
{    "code": "00000",    "data": {        "orderId": "123",        "clientOid": ""    },    "msg": "success",    "requestTime": 1627293504612}
```

 

### 返回参数 ​

| 返回字段 | 参数类型 | 字段说明 |
| --- | --- | --- |
| orderId | String | 订单Id |
| clientOid | String | 客户端自定义Id |

### 您的阅读体验如何？

★

★

★

★

★

反馈建议