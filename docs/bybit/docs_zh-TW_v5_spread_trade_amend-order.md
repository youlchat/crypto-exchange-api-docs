[跳至主要内容](#)

本頁導覽

信息

您只能修改那些 未成交 或者 部分成交 的訂單。

### HTTP請求 ​

POST /v5/spread/order/amend   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| symbol | true | string | 價差產品名稱 |
| orderId | false | string | 價差訂單ID. orderId 和 orderLinkId 必傳其中一個 |
| orderLinkId | false | string | 用戶自定義訂單ID. orderId 和 orderLinkId 必傳其中一個 |
| qty | false | string | 訂單數量 qty 和 price 必須傳其中一個 |
| price | false | string | 訂單價格 qty 和 price 必須傳其中一個 傳price="" 表示價格不變, 如果設置price="0" 表示價格將修改為0. |

信息

ack僅表示請求被成功接受. 請使用websocket-order推送來確認訂單狀態

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| orderId | string | 價差訂單ID |
| orderLinkId | string | 用戶自定義訂單ID |

### 請求示例 ​

```codeBlockLines_e6Vv
POST /v5/spread/order/amend HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXXX-BAPI-API-KEY: XXXXXXX-BAPI-TIMESTAMP: 1744083949347X-BAPI-RECV-WINDOW: 5000Content-Type: application/jsonContent-Length: 115{    "symbol": "SOLUSDT_SOL/USDT",    "orderLinkId": "1744072052193428475",    "price": "14",    "qty": "0.2"}
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "OK",    "result": {        "orderId": "b0e6c938-9731-4122-8552-01e6dc06b303",        "orderLinkId": "1744072052193428475"    },    "retExtInfo": {},    "time": 1744083952599}
```

 

- HTTP請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例