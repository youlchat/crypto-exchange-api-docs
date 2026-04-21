[跳至主要内容](#)

本頁導覽

信息

API key 需要「理財」權限

備註

僅 duration = Fixed 的持倉支持設置自動複投。您可以從 GET /v5/earn/product?category=OnChain 的響應參數中獲取 duration 的值。

### HTTP 請求 ​

POST /v5/earn/position/modify   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| category | true | string | 產品類別，固定傳 OnChain |
| productId | true | integer | 產品 ID，從 GET /v5/earn/product 獲取 |
| positionId | true | integer | 持倉 ID，從 GET /v5/earn/position 獲取 |
| autoReinvest | true | integer | 自動續期開關。 0 ：關閉， 1 ：開啟 |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| retCode | integer | 返回碼， 0 表示成功 |
| retMsg | string | 返回信息，成功時為 "" |

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
POST /v5/earn/position/modify HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1773732693000X-BAPI-RECV-WINDOW: 5000Content-Type: application/json{    "category": "OnChain",    "productId": 8,    "positionId": 326,    "autoReinvest": 1}
```

 

```codeBlockLines_e6Vv

```

 

```codeBlockLines_e6Vv

```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "",    "result": {},    "retExtInfo": {},    "time": 1773732693032}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例