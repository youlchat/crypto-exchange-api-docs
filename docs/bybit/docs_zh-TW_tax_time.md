[跳至主要内容](#)

本頁導覽

### HTTP 請求 ​

POST /fht/compliance/tax/v3/private/registertime

### 請求參數 ​

無

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| registerTime | string | 特定用戶在平台上註冊的日期 (秒級unix時間戳) |

### 請求示例 ​

```codeBlockLines_e6Vv
POST /fht/compliance/tax/v3/private/registertime HTTP/1.1Host: api.bybit.comX-BAPI-SIGN-TYPE: 2X-BAPI-SIGN: xxxxxxxxxxxxxxX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1671183584043X-BAPI-RECV-WINDOW: 5000Content-Type: application/json{}
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "OK",    "result": {        "registerTime": "1634515200"    },    "retExtInfo": {},    "time": 1671183584270}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例