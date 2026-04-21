[跳至主要内容](#)

本頁導覽

### HTTP 請求 ​

GET /v5/spot-margin-trade/coinstate   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| currency | false | string | 幣名稱，僅限大寫 |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| list | arrayList | Object |
| > currency | string | 幣名稱，僅限大寫 |
| > spotLeverage | string | 現貨借貸槓桿。如果現貨借貸模式關閉，則返回“” |

---

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
GET /v5/spot-margin-trade/coinstate HTTP/1.1Host: api.bybit.comX-BAPI-SIGN: XXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1692696840996X-BAPI-RECV-WINDOW: 5000
```

 

```codeBlockLines_e6Vv

```

 

```codeBlockLines_e6Vv

```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "Success",    "result": {        "list": [            {                "spotLeverage": 3,                "currency": "BTC"            },            {                "spotLeverage": 4,                "currency": "ETH"            },            {                "spotLeverage": 4,                "currency": "AVAX"            },            {                "spotLeverage": 4,                "currency": "EOS"            },            {                "spotLeverage": 4,                "currency": "XRP"            },            {                "spotLeverage": 4,                "currency": "USDT"            },            {                "spotLeverage": 4,                "currency": "GALA"            },            {                "spotLeverage": 4,                "currency": "DOGE"            },            {                "spotLeverage": 4,                "currency": "BIT"            },            {                "spotLeverage": 4,                "currency": "BTC3S"            },            {                "spotLeverage": 4,                "currency": "BTC3L"            },            {                "spotLeverage": 4,                "currency": "EUR"            },            {                "spotLeverage": 4,                "currency": "USDC"            },            {                "spotLeverage": 4,                "currency": "UNI"            },            {                "spotLeverage": 4,                "currency": "SOL"            },            {                "spotLeverage": 4,                "currency": "ADA"            }        ]    },    "retExtInfo": {},    "time": 1756273703314}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例