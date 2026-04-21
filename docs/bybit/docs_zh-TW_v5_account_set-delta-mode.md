[跳至主要内容](#)

本頁導覽

Delta 中性模式旨在為執行 Delta 中性策略的用戶，提升交易體驗。啟用後，符合 Delta 中性標準的倉位在 ADL (自動減倉) 佇列中的排名會較低，從而降低在極端市場條件下被自動減倉的風險。
詳情請參考 Delta 中性模式 幫助文章。

您可以開啟或關閉 Delta 中性模式。如需查詢當前狀態，請使用 查詢交易行為設置 接口，並查看響應中的 deltaEnable 字段。

### HTTP 請求 ​

POST /v5/account/set-delta-mode   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| deltaEnable | true | string | 1 : 開啟； 0 : 關閉 |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| resultStatus | integer | success ; failed |

---

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
POST /v5/account/set-delta-mode HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1773113846000X-BAPI-RECV-WINDOW: 5000Content-Type: application/jsonContent-Length: 20{    "deltaEnable": "1"}
```

 

```codeBlockLines_e6Vv

```

 

```codeBlockLines_e6Vv

```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "success",    "result": {},    "retExtInfo": {},    "time": 1773113846355}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例