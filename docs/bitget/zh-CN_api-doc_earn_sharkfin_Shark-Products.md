[跳到主要内容](#__docusaurus_skipToContent_fallback)

# 鲨鱼鳍产品列表

限速规则: 10次/1s (Uid)

### HTTP请求 ​

- GET  /api/v2/earn/sharkfin/product

请求示例

```codeBlockLines_M058
curl "https://api.bitget.com/api/v2/earn/sharkfin/product?limit=20" \  -H "ACCESS-KEY:your apiKey" \  -H "ACCESS-SIGN:*******" \  -H "ACCESS-PASSPHRASE:*****" \  -H "ACCESS-TIMESTAMP:1659076670000" \  -H "locale:en-US" \  -H "Content-Type: application/json"
```

 

### 请求参数 ​

| 参数名 | 参数类型 | 是否必须 | 描述 |
| --- | --- | --- | --- |
| coin | String | 是 | 币种 |
| limit | String | 否 | 查询条数 默认20，最大100 |
| idLessThan | String | 否 | 请求此ID之后（更新的数据）的分页内容，传的值为对应接口的 endId |

返回示例

```codeBlockLines_M058
{    "code": "00000",    "msg": "success",    "requestTime": 1696754489003,    "data": {        "resultList": [            {                "productId": "1",                "productName": "USDT/ETH_20231009",                "productCoin": "ETH",                "subscribeCoin": "USDT",                "farmingStartTime": "1696744800000",                "farmingEndTime": "1696831200000",                "lowerRate": "7.06",                "defaultRate": "7",                "upperRate": "8.8",                "period": "7",                "interestStartTime": "1696838400000",                "status": "in_progress",                "minAmount": "0.1",                "limitAmount": "500001.0",                "soldAmount": "310187.2",                "endTime": "1696831200000",                "startTime": "1696744800000"            }        ],        "endId": "1"    }}
```

 

### 返回参数 ​

| 返回字段 | 参数类型 | 字段说明 |
| --- | --- | --- |
| resultList | List < Object > | 鲨鱼鳍产品信息 |
| productId | String | 产品Id |
| productName | String | 产品名称 |
| productCoin | String | 产品申购币种 |
| subscribeCoin | String | 派息币种 |
| farmingStartTime | String | 开始时间，Unix毫秒时间戳 |
| farmingEndTime | String | 停止时间，Unix毫秒时间戳 |
| lowerRate | String | 费率最小值 |
| defaultRate | String | 费率默认值 |
| upperRate | String | 费率最大值 |
| period | String | 投资期限 |
| interestStartTime | String | 计息开始时间 |
| status | String | 产品状态  not_started 预热中  in_progress 申购中  paused 已暂停  interest_pending 计息中  settle_pending 待结算  settled 已结算  redeemed 已赎回  sold_out 已售罄 |
| minAmount | String | 产品最小限额 |
| limitAmount | String | 产品额度 若无限制则返回 unlimited |
| soldAmount | String | 已售额度 |
| endTime | String | 开始时间  Unix时间戳的毫秒数格式 |
| startTime | String | 结束时间 Unix时间戳的毫秒数格式 |

### 您的阅读体验如何？

★

★

★

★

★

反馈建议