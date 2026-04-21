[跳至主要内容](#)

本頁導覽

取消詢價單。 每秒最多 50 次請求

信息

- 至少需傳遞 rfqId 或 rfqLinkId。
- 若同時傳遞 rfqId 和 rfqLinkId，則以 rfqId 為準。

### HTTP 請求 ​

POST /v5/rfq/cancel-rfq   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| rfqId | false | string | 詢價單 ID |
| rfqLinkId | false | string | 詢價單自定義 ID |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| rfqId | string | 詢價單 ID |
| rfqLinkId | string | 詢價單自定義 ID |

### 請求示例 ​

```codeBlockLines_e6Vv
POST /v5/rfq/cancel-rfq HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXXX-BAPI-API-KEY: XXXXXXX-BAPI-TIMESTAMP: 1744083949347X-BAPI-RECV-WINDOW: 5000Content-Type: application/jsonContent-Length: 115{    "rfqId": "1756871488168105512459181956436945"}
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "OK",    "result": {        "rfqId": "1756871488168105512459181956436945",        "rfqLinkId": ""    },    "retExtInfo": {},    "time": 1756871494507}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例