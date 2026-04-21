[跳到主要内容](#__docusaurus_skipToContent_fallback)

# 查询兑换BGB币种

限速规则 10次/1s (UID)

### 描述 ​

获取小额兑换bgb 币种列表

### HTTP请求 ​

- GET /api/v2/convert/bgb-convert-coin-list

请求示例

```codeBlockLines_M058
curl "https://api.bitget.com/api/v2/convert/bgb-convert-coin-list" \   -H "ACCESS-KEY:*******" \   -H "ACCESS-SIGN:*" \   -H "ACCESS-PASSPHRASE:*" \   -H "ACCESS-TIMESTAMP:1659076670000" \   -H "locale:en-US" \   -H "Content-Type: application/json" \
```

 

### 请求参数 ​

N/A

返回示例

```codeBlockLines_M058
{    "code": "00000",    "msg": "success",    "requestTime": 1703831563264,    "data": {        "coinList": [            {                "coin": "SEAM",                "available": "0.00303329",                "bgbEstAmount": "0.03794680",                "precision": "8",                "feeDetail": [                    {                        "feeRate": "0.02",                        "fee": "0.00075893"                    }                ],                "cTime": "1703831563514"            }        ]    }}
```

 

### 返回参数 ​

| 返回字段 | 参数类型 | 字段说明 |
| --- | --- | --- |
| coin | String | 币种名称 |
| available | String | 币种账户可用 |
| bgbEstAmount | String | 预期可兑换BGB数量 |
| precision | String | 兑换精度 固定值 |
| feeDetail | String | 手续费明细 |
| > feeRate | String | 手续费率 |
| > fee | String | 手续费数额 |
| cTime | String | 当前时间 |

### 您的阅读体验如何？

★

★

★

★

★

反馈建议