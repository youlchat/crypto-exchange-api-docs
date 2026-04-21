[跳至主要内容](#)

本頁導覽

查詢指定交易對的最大下單數量。

### HTTP請求 ​

GET /v5/spread/max-qty   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| symbol | true | string | 價差交易對名稱 |
| side | true | string | 訂單方向. 1 : 買, 2 : 賣 |
| orderPrice | true | string | 下單價格 |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| ab | string | 最大下單數量 |

### 請求示例 ​

```codeBlockLines_e6Vv
GET /v5/spread/max-qty?symbol=SOLUSDT_SOL/USDT&side=1&orderPrice=50000 HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXXX-BAPI-API-KEY: XXXXXXX-BAPI-TIMESTAMP: 1773230920000X-BAPI-RECV-WINDOW: 5000Content-Type: application/json
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "Success",    "result": {        "ab": "1992.55199490"    },    "retExtInfo": {},    "time": 1774318807656}
```

 

- HTTP請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例