[跳至主要内容](#)

本頁導覽

信息

- 如果輸入參數中傳入了 currency ，則按幣查詢；如果輸入參數中沒有傳入 currency ，則查詢所有已配置的幣

### HTTP 請求 ​

GET /v5/spot-margin-trade/position-tiers   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| currency | false | string | 幣名稱，僅限大寫 |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| list | array | Object |
| > currency | string | 幣名稱，僅限大寫 |
| > positionTiersRatioList | string | Object |
| >> tier | string | 等級。從小到大顯示 |
| >> borrowLimit | string | 等級累積借款限額 |
| >> positionMMR | string | 借款佔用維持保證金比率。精確到8位小數 |
| >> positionIMR | string | 借款佔用初始保證金比率。精確到8位小數 |
| >> maxLeverage | string | 最大借貸槓桿 |

---

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
GET /v5/spot-margin-trade/position-tiers?currency=BTC HTTP/1.1Host: api.bybit.comX-BAPI-SIGN: XXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1692696840996X-BAPI-RECV-WINDOW: 5000
```

 

```codeBlockLines_e6Vv

```

 

```codeBlockLines_e6Vv

```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "OK",    "result": {        "list": [            {                "currency": "BTC",                "positionTiersRatioList": [                    {                        "tier": "1",                        "borrowLimit": "390",                        "positionMMR": "0.04",                        "positionIMR": "0.2",                        "maxLeverage": "5"                    },                    {                        "tier": "2",                        "borrowLimit": "391",                        "positionMMR": "0.04",                        "positionIMR": "0.25",                        "maxLeverage": "4"                    },                    {                        "tier": "3",                        "borrowLimit": "392",                        "positionMMR": "0.04",                        "positionIMR": "0.33333333",                        "maxLeverage": "3"                    },                    {                        "tier": "4",                        "borrowLimit": "393",                        "positionMMR": "0.04",                        "positionIMR": "0.5",                        "maxLeverage": "2"                    }                ]            }        ]    },    "retExtInfo": "{}",    "time": 1756272543440}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例