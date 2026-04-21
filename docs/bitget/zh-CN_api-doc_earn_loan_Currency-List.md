[跳到主要内容](#__docusaurus_skipToContent_fallback)

# 查询支持质押币种

限速规则 10次/1s (IP)

### 描述 ​

查询支持质押的币种数据列表

### HTTP请求 ​

- GET /api/v2/earn/loan/public/coinInfos

请求示例

```codeBlockLines_M058
curl "https://api.bitget.com/api/v2/earn/loan/public/coinInfos" \  -H "ACCESS-KEY:your apiKey" \  -H "ACCESS-SIGN:*******" \  -H "ACCESS-PASSPHRASE:*****" \  -H "ACCESS-TIMESTAMP:1659076670000" \  -H "locale:en-US" \  -H "Content-Type: application/json"
```

 

### 请求参数 ​

| 参数名 | 参数类型 | 是否必须 | 描述 |
| --- | --- | --- | --- |
| coin | String | 否 | 币种, BTC |

返回示例

```codeBlockLines_M058
{  "code": "00000",  "msg": "success",  "requestTime": 1692433281223,  "data": {    "loanInfos": [      {        "coin": "USDT",        "hourRate7D": "0.00000617",        "rate7D": "0.054",        "hourRate30D": "0.00000879",        "rate30D": "0.077",        "minUsdt": "200",        "maxUsdt": "1000000",        "min": "200",        "max": "1000000"      }  ],  "pledgeInfos": [    {      "coin": "MATIC",      "initRate": "0.6",      "supRate": "0.75",      "forceRate": "0.83",      "minUsdt": "0",      "maxUsdt": "200000"    }  ]  } }
```

 

### 返回参数 ​

| 返回字段 | 参数类型 | 字段说明 |
| --- | --- | --- |
| loanInfos | String | 可借币种列表 |
| >coin | String | 已借币种 |
| >hourRate7D | String | 7天固定利率每小时百分比 |
| >rate7D | String | 7天固定利率年化百分比 |
| >hourRate30D | String | 30天固定利率每小时百分比 |
| >rate30D | String | 30天固定利率年化百分比 |
| >minUsdt | String | 最小可借限额 usdt |
| >maxUsdt | String | 最大可借限额 usdt |
| >min | String | 最小可借数量 |
| >max | String | 最大可借数量 |
| pledgeInfos | String | 可抵押币种列表 |
| >coin | String | 抵押币种 |
| >initRate | String | 初始质押率百分比 |
| >supRate | String | 补保质押率百分比 |
| >forceRate | String | 强平质押率百分比 |
| >minUsdt | String | 最小质押限额 usdt |
| >maxUsdt | String | 最大质押限额 usdt |

### 您的阅读体验如何？

★

★

★

★

★

反馈建议