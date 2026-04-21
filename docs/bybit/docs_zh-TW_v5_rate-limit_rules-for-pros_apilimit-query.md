[跳至主要内容](#)

本頁導覽

### 查詢 API 速率限制 ​

> API 速率限制：每秒 50 個請求

信息

- 母帳戶能查詢自己和子帳戶的頻率
- 子帳戶只能查詢自己的頻率

### HTTP 請求 ​

GET /v5/apilimit/query   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| uids | true | string | uid列表，多個以逗號隔開 |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| list | array | Object |
| > uids | string | uid列表，多個以逗號隔開 |
| > bizType | string | 業務類型 |
| > rate | integer | api rate limit 每秒頻率 |

### 響應參數 ​

```codeBlockLines_e6Vv
GET /v5/apilimit/query?uids=290118 HTTP/1.1Host: api.bybit.comX-BAPI-SIGN: XXXXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1728460942776X-BAPI-RECV-WINDOW: 5000Content-Type: application/jsonContent-Length: 2
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "success",    "result": {        "list": [            {                "uids": "290118",                "bizType": "SPOT",                "rate": 600            },            {                "uids": "290118",                "bizType": "DERIVATIVES",                "rate": 400            }        ]    },    "retExtInfo": {},    "time": 1754894341984}
```

 

- 查詢 API 速率限制
- HTTP 請求
- 請求參數
- 響應參數
- 響應參數
- 響應示例