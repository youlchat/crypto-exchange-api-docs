[跳至主要内容](#)

本頁導覽

您可以查詢最多過去6個月的借貸利率數據

信息

- 需要鑒權, API密鑰需要有"現貨"權限
- 僅支持統一帳戶訪問
- 返回的是公共數據, i.e., 不同用戶在查詢相同的vip等級時, 拿到的是相同的歷史利率

### HTTP 請求 ​

GET /v5/spot-margin-trade/interest-rate-history   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| currency | true | string | 幣種名稱, 必須大寫 |
| vipLevel | false | string | VIP等級 請注意對於"No VIP", 需要傳入"No%20VIP" 若不傳, 則返回匹配您帳戶等級的數據 |
| startTime | false | integer | 開始時間戳 (毫秒) 兩個時間參數要麼都傳要麼都不傳 當都不傳時, 默認返回過去7天的數據 當都傳時, 最多支持30天的時間跨度 |
| endTime | false | integer | 結束時間戳 (毫秒) |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| list | array < object > |  |
| > timestamp | long | 時間 |
| > currency | string | 幣種名稱 |
| > hourlyBorrowRate | string | 每小時利率 |
| > vipLevel | string | VIP等級 |

### 請求示例 ​

- HTTP
- Python

```codeBlockLines_e6Vv
GET /v5/spot-margin-trade/interest-rate-history?currency=USDC&vipLevel=No%20VIP&startTime=1721458800000&endTime=1721469600000 HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1721891663064X-BAPI-RECV-WINDOW: 5000
```

 

```codeBlockLines_e6Vv

```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "OK",    "result": {        "list": [            {                "timestamp": 1721469600000,                "currency": "USDC",                "hourlyBorrowRate": "0.000014621596",                "vipLevel": "No VIP"            },            {                "timestamp": 1721466000000,                "currency": "USDC",                "hourlyBorrowRate": "0.000014621596",                "vipLevel": "No VIP"            },            {                "timestamp": 1721462400000,                "currency": "USDC",                "hourlyBorrowRate": "0.000014621596",                "vipLevel": "No VIP"            },            {                "timestamp": 1721458800000,                "currency": "USDC",                "hourlyBorrowRate": "0.000014621596",                "vipLevel": "No VIP"            }        ]    },    "retExtInfo": "{}",    "time": 1721899048991}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例