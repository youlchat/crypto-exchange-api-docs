[跳到主要内容](#__docusaurus_skipToContent_fallback)

# 获取计划委托触发条件单

普通用户10次/S 根据uid限频

### 描述 ​

获取计划委托触发条件单（计划委托触发后执行的合约订单）

### HTTP请求 ​

- GET /api/v2/mix/order/plan-sub-order

请求示例

```codeBlockLines_M058
curl "https://api.bitget.com/api/v2/mix/order/plan-sub-order?planOrderId=xxxxxxxxxxxxxxxxxx&productType=USDT-FUTURES&planType=normal_plan" \   -H "ACCESS-KEY:*******" \   -H "ACCESS-SIGN:*" \   -H "ACCESS-PASSPHRASE:*" \   -H "ACCESS-TIMESTAMP:1659076670000" \   -H "locale:en-US" \   -H "Content-Type: application/json" 
```

 

### 请求参数 ​

| 参数名 | 参数类型 | 是否必须 | 描述 |
| --- | --- | --- | --- |
| planOrderId | String | 是 | 计划委托订单ID |
| productType | String | 是 | 产品类型  USDT-FUTURES U本位合约  COIN-FUTURES 币本位合约  USDC-FUTURES USDC合约 |
| planType | String | 是 | 计划委托类型  normal_plan 普通计划委托  track_plan 追踪委托 |

返回示例

```codeBlockLines_M058
{    "code": "00000",    "msg": "success",    "requestTime": 1710813939206,    "data": [        {            "orderId": "xxxxxxxxxxxxx",            "price": "0.4188",            "type": "limit",            "status": "success"        }    ]}
```

 

### 返回参数 ​

| 返回字段 | 参数类型 | 字段说明 |
| --- | --- | --- |
| orderId | String | 合约订单ID |
| price | String | 委托价格 |
| type | String | 订单类型  limit限价  market市价 |
| status | String | 计划委托单触发状态  success: 执行成功  fail: 执行失败  cancelled: 取消  in_progress: 下单中  in_progress_tracking: 执行追踪中 |

### 您的阅读体验如何？

★

★

★

★

★

反馈建议