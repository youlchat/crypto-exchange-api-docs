[跳至主要内容](#)

本頁導覽

### HTTP 請求 ​

GET /v5/lending/account   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| coin | true | string | 幣種名稱 |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| coin | string | 幣種名稱 |
| principalInterest | string | 可贖回收益 |
| principalQty | string | 可贖回本金金額, 計算公式: min(用戶剩餘本金, 用戶當日可贖回額度) |
| principalTotal | string | 可贖回總計 |
| quantity | string | 當前存入本金 |

### 請求示例 ​

```codeBlockLines_e6Vv
GET /v5/lending/account?coin=ETH HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1682049556563X-BAPI-RECV-WINDOW: 5000
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "OK",    "result": {        "coin": "BTC",        "principalInterest": "0",        "principalQty": "1",        "principalTotal": "1",        "quantity": "1"    },    "retExtInfo": {},    "time": 1682049706988}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例