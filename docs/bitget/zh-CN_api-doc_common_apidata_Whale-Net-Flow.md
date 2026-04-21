[跳到主要内容](#__docusaurus_skipToContent_fallback)

# 获取现货每日大单净流入信息

限速规则 1次/1s (IP)

### 描述 ​

获取现货每日大单净流入信息

### HTTP请求 ​

- GET /api/v2/spot/market/whale-net-flow

请求示例

```codeBlockLines_M058
curl "https://api.bitget.com/api/v2/spot/market/whale-net-flow?symbol=BTCUSDT"
```

 

### 请求参数 ​

| 参数名 | 参数类型 | 是否必须 | 描述 |
| --- | --- | --- | --- |
| symbol | String | 是 | 交易对名称 |

返回示例

```codeBlockLines_M058
{    "code": "00000",    "msg": "success",    "requestTime": 1656589586807,    "data": [        {            "volume": "-1.1",            "date": "1713942000000"        },        {            "volume": "-1.1",            "date": "1713942000000"        },        {            "volume": "-1.1",            "date": "1713942000000"        },        {            "volume": "-1.1",            "date": "1713942000000"        },        {            "volume": "-1.1",            "date": "1713942000000"        }    ]}
```

 

### 返回参数 ​

| 返回字段 | 参数类型 | 字段说明 |
| --- | --- | --- |
| volume | String | 买入卖出量(左币) |
| date | String | 时间 |

### 您的阅读体验如何？

★

★

★

★

★

反馈建议