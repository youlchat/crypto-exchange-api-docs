[跳至主要内容](#)

本頁導覽

提示

在贖回本金時，系統還會自動贖回當前的收益。

### HTTP 請求 ​

POST /v5/lending/redeem   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| coin | true | string | 幣種名稱 |
| quantity | ture | string | 贖回數量 |
| serialNo | false | string | 序列號，即自定義ID. 若不傳入，則系統自建 |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| coin | string | 幣種名稱 |
| createdTime | string | 創建時間戳 (毫秒) |
| orderId | string | 訂單ID |
| principalQty | string | 贖回數量 |
| serialNo | string | 序列號 |
| status | string | 訂單狀態. 0 : 初始, 1 : 處理中, 2 : 成功, 10 : 失敗 |
| updatedTime | string | 更新時間戳 (毫秒) |

### 請求示例 ​

```codeBlockLines_e6Vv
POST /v5/lending/redeem HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1682048277724X-BAPI-RECV-WINDOW: 5000Content-Type: application/json{    "coin": "BTC",    "quantity": "0.1",    "serialNo": null}
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "OK",    "result": {        "coin": "BTC",        "createdTime": "1682048277963",        "orderId": "1403517113428086272",        "principalQty": "0.1",        "serialNo": "14035171132183710722373",        "status": "0",        "updatedTime": "1682048277963"    },    "retExtInfo": {},    "time": 1682048278001}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例