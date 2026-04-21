[跳到主要内容](#__docusaurus_skipToContent_fallback)

# 获取合约VIP费率

限速规则：10次/秒/IP

### 描述 ​

获取VIP费率

### HTTP请求 ​

- GET /api/v2/mix/market/vip-fee-rate

请求示例

```codeBlockLines_M058
curl "https://api.bitget.com/api/v2/mix/market/vip-fee-rate"
```

 

### 请求参数 ​

N/A

返回示例

```codeBlockLines_M058
{    "code": "00000",    "msg": "success",    "requestTime": 1695794449789,    "data": [        {            "level": "1",            "dealAmount": "100000",            "assetAmount": "50000",            "takerFeeRate": "0.0006",            "makerFeeRate": "0.0004",            "btcWithdrawAmount": "300",            "usdtWithdrawAmount": "5000000"        },        {            "level": "2",            "dealAmount": "200000",            "assetAmount": "500000",            "takerFeeRate": "0.0006",            "makerFeeRate": "0.0004",            "btcWithdrawAmount": "300",            "usdtWithdrawAmount": "5000000"        },        {            "level": "3",            "dealAmount": "300000",            "assetAmount": "1000000",            "takerFeeRate": "0.0006",            "makerFeeRate": "0.0004",            "btcWithdrawAmount": "300",            "usdtWithdrawAmount": "5000000"        },        {            "level": "4",            "dealAmount": "400000",            "assetAmount": "2000000",            "takerFeeRate": "0.0006",            "makerFeeRate": "0.0004",            "btcWithdrawAmount": "500",            "usdtWithdrawAmount": "8500000"        },        {            "level": "5",            "dealAmount": "500000",            "assetAmount": "3000000",            "takerFeeRate": "0.0006",            "makerFeeRate": "0.0004",            "btcWithdrawAmount": "500",            "usdtWithdrawAmount": "8500000"        }    ]}
```

 

### 返回参数 ​

| 返回字段 | 参数类型 | 字段说明 |
| --- | --- | --- |
| > level | String | VIP等级 |
| > dealAmount | String | 近30日累计成交额，USDT |
| > assetAmount | String | 资产总额，USDT |
| > takerFeeRate | String | taker费率, '0.000425' 表示 万4.25 |
| > makerFeeRate | String | maker费率, '0.00006' 表示 万0.6 |
| > btcWithdrawAmount | String | 24小时提币限额 (BTC) |
| > usdtWithdrawAmount | String | 24小时提币限额 (USDT) |

### 您的阅读体验如何？

★

★

★

★

★

反馈建议