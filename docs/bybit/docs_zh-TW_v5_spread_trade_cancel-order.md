[跳至主要内容](#)

本頁導覽

### HTTP請求 ​

POST /v5/spread/order/cancel   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| orderId | false | string | 價差訂單ID. orderId 和 orderLinkId 必傳其中一個 |
| orderLinkId | false | string | 用戶自定義ID. orderId 和 orderLinkId 必傳其中一個 |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| orderId | string | 價差訂單ID |
| orderLinkId | string | 用戶自定義ID |

信息

ack僅表示請求被成功接受. 請使用websocket-order推送來確認訂單狀態

### 請求示例 ​

```codeBlockLines_e6Vv
POST /v5/spread/order/cancel HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXXXX-BAPI-API-KEY: XXXXXXXX-BAPI-TIMESTAMP: 1744090699418X-BAPI-RECV-WINDOW: 5000Content-Type: application/jsonContent-Length: 48{    "orderLinkId": "1744072052193428476"}
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "OK",    "result": {        "orderId": "4496253b-b55b-4407-8c5c-29629d169caf",        "orderLinkId": "1744072052193428476"    },    "retExtInfo": {},    "time": 1744090702715}
```

 

- HTTP請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例