[跳至主要内容](#)

本頁導覽

信息

透過 OpenAPI 端點借款僅支持浮動利率借款。

### HTTP 請求 ​

POST /v5/account/borrow   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| coin | true | string | 幣名稱，僅限大寫 |
| amount | true | string | 借款金額 |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| result | array | Object |
| > coin | string | 幣名稱，僅限大寫 |
| > amount | string | 借款金額 |

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
POST /v5/account/borrow HTTP/1.1Host: api.bybit.comX-BAPI-SIGN: XXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1675842997277X-BAPI-RECV-WINDOW: 5000Content-Type: application/json{    "coin":"BTC",    "amount":"0.01"}
```

 

```codeBlockLines_e6Vv

```

 

```codeBlockLines_e6Vv

```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "success",    "result": {        "coin": "BTC",        "amount": "0.01"    },    "retExtInfo": {},    "time": 1756197991955}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例