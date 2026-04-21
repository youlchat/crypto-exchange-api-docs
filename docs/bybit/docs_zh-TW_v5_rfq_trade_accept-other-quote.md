[跳至主要内容](#)

本頁導覽

接受非 LP 報價 每秒最多 50 個請求

信息

- 用戶确认接受非 LP 報價

### HTTP 請求 ​

POST /v5/rfq/accept-other-quote   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| rfqId | true | string | 詢價单ID |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| result | object |  |
| > rfqId | string | 詢價单ID |

### 請求示例 ​

```codeBlockLines_e6Vv
POST /v5/rfq/accept-other-quote HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXXX-BAPI-API-KEY: XXXXXXX-BAPI-TIMESTAMP: 1744083949347X-BAPI-RECV-WINDOW: 5000Content-Type: application/jsonContent-Length: 115{  "rfqId":"1754364447601610516653123084412812", }
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "OK",    "result": {        "rfqId": "1754364447601610516653123084412812"    },    "retExtInfo": {},    "time": 1757405933132}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例