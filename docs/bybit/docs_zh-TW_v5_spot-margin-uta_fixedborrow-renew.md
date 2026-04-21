[跳至主要内容](#)

本頁導覽

### HTTP 請求 ​

POST /v5/spot-margin-trade/fixedborrow-renew   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| loanId | true | string | 借款合約 ID |
| qty | false | string | 續借數量。未輸入則將剩餘全部金額續借；輸入則按輸入的數量續借 |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| result | string | Success ：成功 / Failure ：失敗 |

---

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
POST /v5/spot-margin-trade/fixedborrow-renew HTTP/1.1Host: api.bybit.comX-BAPI-SIGN: XXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1692696840996X-BAPI-RECV-WINDOW: 5000Content-Type: application/json{    "loanId": "2092341042506646784"}
```

 

```codeBlockLines_e6Vv

```

 

```codeBlockLines_e6Vv

```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "success",    "result": "Success",    "retExtInfo": {},    "time": 1775617874744}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例