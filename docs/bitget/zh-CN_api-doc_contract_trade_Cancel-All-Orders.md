[跳到主要内容](#__docusaurus_skipToContent_fallback)

# 一键全撤

普通用户1次/S 根据uid限频

### 描述 ​

### HTTP请求 ​

- POST /api/v2/mix/order/cancel-all-orders

请求示例

```codeBlockLines_M058
curl -X POST "https://api.bitget.com/api/v2/mix/order/cancel-all-orders" \  -H "ACCESS-KEY:your apiKey" \  -H "ACCESS-SIGN:*" \  -H "ACCESS-PASSPHRASE:*" \  -H "ACCESS-TIMESTAMP:1659076670000" \  -H "locale:zh-CN" \  -H "Content-Type: application/json" \  -d '{    "productType": "USDT-FUTURES",    "marginCoin": "USDT"}'
```

 

### 请求参数 ​

| 参数名 | 参数类型 | 是否必须 | 描述 |
| --- | --- | --- | --- |
| productType | String | 是 | 产品类型  USDT-FUTURES U本位合约  COIN-FUTURES 币本位合约  USDC-FUTURES USDC合约 |
| marginCoin | String | 否 | 保证金币种, 必须大写 |
| requestTime | String | 否 | 请求时间 Unix毫秒时间戳格式 |
| receiveWindow | String | 否 | 有效窗口期 单位毫秒 窗口期不超过60s |

返回示例

```codeBlockLines_M058
{    "code": "00000",    "data": {        "successList": [            {                "orderId": "121211212122",                "clientOid": "BITGET#121211212122"            }        ],        "failureList": [            {                "orderId": "232",                "clientOid": "321342",                "errorMsg": "notExistend"            }        ]    },    "msg": "success",    "requestTime": 1627293504612}
```

 

### 返回参数 ​

| 返回字段 | 参数类型 | 字段说明 |
| --- | --- | --- |
| successList | List < Object > | 所撤成功单集合。 |
| > orderId | String | 订单id |
| > clientOid | String | 自定义订单id |
| failureList | List < Object > | 所撤失败单集合。 |
| > orderId | String | 订单id |
| > clientOid | String | 自定义订单id |
| > errorMsg | String | 失败原因 |
| > errorCode | String | 错误码 |

### 您的阅读体验如何？

★

★

★

★

★

反馈建议