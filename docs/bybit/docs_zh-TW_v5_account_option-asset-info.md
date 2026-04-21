[跳至主要内容](#)

本頁導覽

查詢帳戶下各幣種的期權資產盈虧信息。

### HTTP 請求 ​

GET /v5/account/option-asset-info   Copy
### 請求參數 ​

無

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| result | array < object > | 資產盈虧信息列表 |
| > coin | string | 幣種 |
| > totalDelta | string | 總Delta。僅包含期權 持倉 的總Delta |
| > totalRPL | string | 總已實現盈虧 |
| > totalUPL | string | 總未實現盈虧 |
| > assetIM | string | 資產初始保證金。包含期權 掛單 所占用的IM |
| > assetMM | string | 資產維持保證金。包含期權 掛單 所占用的MM |
| > sendTime | number | 快照時間戳（毫秒） |

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
GET /v5/account/option-asset-info HTTP/1.1Host: api.bybit.comX-BAPI-SIGN: XXXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1773230920000X-BAPI-RECV-WINDOW: 5000
```

 

```codeBlockLines_e6Vv

```

 

```codeBlockLines_e6Vv

```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "Success",    "result": {        "result": [            {                "totalDelta": "0.0118",                "assetIM": "0.0000",                "totalUPL": "-47.6318",                "totalRPL": "-0.2790",                "assetMM": "0.0000",                "coin": "BTC",                "sendTime": 1773230923530            }        ]    },    "retExtInfo": {},    "time": 1773230923533}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例