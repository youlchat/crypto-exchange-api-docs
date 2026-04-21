[跳到主要内容](#__docusaurus_skipToContent_fallback)

# 资金账户

限速规则: 5次/1s (Uid)

资金账户  禁止子账户请求

### HTTP请求 ​

- GET  /api/v2/account/funding-assets

请求示例

```codeBlockLines_M058
curl "https://api.bitget.com/api/v2/account/funding-assets" \  -H "ACCESS-KEY:your apiKey" \  -H "ACCESS-SIGN:*******" \  -H "ACCESS-PASSPHRASE:*****" \  -H "ACCESS-TIMESTAMP:1659076670000" \  -H "locale:en-US" \  -H "Content-Type: application/json"
```

 

### 请求参数 ​

| 参数名 | 参数类型 | 是否必须 | 描述 |
| --- | --- | --- | --- |
| coin | String | 否 | 默认查询所有币种 |

返回示例

```codeBlockLines_M058
{  "code": "00000",  "msg": "success",  "requestTime": 1712129301188,  "data": [    {      "coin": "USDT",      "available": "326",      "frozen": "",      "usdtValue": "326"    }  ]}
```

 

### 返回参数 ​

| 返回字段 | 参数类型 | 字段说明 |
| --- | --- | --- |
| data | List < Object > | 资产列表 |
| > coin | String | 币种 |
| > available | String | 可用 |
| > frozen | String | 冻结 |
| > usdtValue | String | 折合USDT金额 |

### 您的阅读体验如何？

★

★

★

★

★

反馈建议