[跳到主要内容](#__docusaurus_skipToContent_fallback)

# 一键市价平仓

限速规则: 1次/1s (uid)

### 描述 ​

市价平仓

### HTTP请求 ​

- POST /api/v2/mix/order/close-positions

请求示例

```codeBlockLines_M058
curl -X POST "https://api.bitget.com/api/v2/mix/order/close-positions" \  -H "ACCESS-KEY:your apiKey" \  -H "ACCESS-SIGN:*" \  -H "ACCESS-PASSPHRASE:*" \  -H "ACCESS-TIMESTAMP:1659076670000" \  -H "locale:zh-CN" \  -H "Content-Type: application/json" \  -d '{"symbol": "BTCUSDT","productType":"USDT-FUTURES","holdSide": "long"}'
```

 

### 请求参数 ​

| 参数名 | 参数类型 | 是否必须 | 描述 |
| --- | --- | --- | --- |
| symbol | String | 否 | 交易对 |
| holdSide | String | 可选 | 持仓方向  1.买卖（单向持仓）模式下：可不填，若填则忽略。  2.开平仓模式（双向持仓）下： 若不传，则平全部方向；若传，则平指定方向。  long ：多仓 ， short ：空仓 |
| productType | String | 是 | 产品类型  USDT-FUTURES U本位合约  COIN-FUTURES 币本位合约  USDC-FUTURES USDC合约 |

返回示例

```codeBlockLines_M058
{    "code": "00000",     "data": {        "successList": [            {                "orderId": "123",                 "clientOid": "xxxxx",                "symbol": "BTCUSDT"            }        ],         "failureList": [            {                "orderId": "1234",                 "clientOid": "321",                 "symbol": "BTCUSDT",                "errorMsg": "xxxxx",                 "errorCode": "xxxx"            }        ]    },     "msg": "success",     "requestTime": 1627293504612}
```

 

### 返回参数 ​

| 返回字段 | 参数类型 | 字段说明 |
| --- | --- | --- |
| successList | List < Object > | 平仓成功单集合。 |
| > orderId | String | 订单id |
| > clientOid | String | 自定义订单id |
| > symbol | String | 交易对 |
| failureList | List < Object > | 平仓失败单集合  交割币对交割中、风控处理中等原因可能会导致平仓失败 |
| > orderId | String | 订单id |
| > clientOid | String | 自定义订单id |
| > symbol | String | 交易对 |
| > errorMsg | String | 失败原因 |
| > errorCode | String | 错误码 |

### 您的阅读体验如何？

★

★

★

★

★

反馈建议