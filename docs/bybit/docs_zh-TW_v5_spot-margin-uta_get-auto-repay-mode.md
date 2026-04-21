[跳至主要内容](#)

本頁導覽

獲取現貨自動還款模式

### HTTP 請求 ​

GET /v5/spot-margin-trade/get-auto-repay-mode   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| currency | false | string | 幣名稱，僅限大寫. 如果沒有指定 currency 參數，則返回所有貨幣自動還款模式。 |

---

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| data | array | Object |
| > currency | string | 幣名稱，僅限大寫. |
| > autoRepayMode | string | 1 : 開啟 0 : 關閉 |

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
GET /v5/spot-margin-trade/get-auto-repay-mode?currency=ETH HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1672299806626X-BAPI-RECV-WINDOW: 5000Content-Type: application/json
```

 

```codeBlockLines_e6Vv

```

 

```codeBlockLines_e6Vv

```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "Success",    "result": {        "data": [            {                "autoRepayMode": "1",                "currency": "ETH"            }        ]    },    "retExtInfo": {},    "time": 1766977353904}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例