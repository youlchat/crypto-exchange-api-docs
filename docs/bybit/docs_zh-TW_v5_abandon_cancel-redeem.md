[跳至主要内容](#)

本頁導覽

### HTTP 請求 ​

POST /v5/lending/redeem-cancel   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| coin | false | string | Coin name |
| orderId | false | string | The order ID of redemption |
| serialNo | false | string | Serial no. The customised ID of redemption |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| orderId | string | Order ID |
| serialNo | string | Serial No |
| updatedTime | string | Updated timestamp (ms) |

### 請求示例 ​

```codeBlockLines_e6Vv
POST /v5/lending/redeem-cancel HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1682048277724X-BAPI-RECV-WINDOW: 5000Content-Type: application/json{    "coin": "BTC",    "orderId": "1403517113428086272",    "serialNo": null}
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "OK",    "result": {        "orderId": "1403517113428086272",        "serialNo": "linear004",        "updatedTime": "1682048277963"    },    "retExtInfo": {},    "time": 1682048278001}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例