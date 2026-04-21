[跳至主要内容](#)

本頁導覽

設定現貨自動還款模式

信息

1. - 若未指定 currency 參數，則所有幣種均啟用自動還款。
2. - 如果將某幣種的 autoRepayMode 設定為 1，系統將每小時 0 分鐘和 30 分鐘自動以該幣種進行非資產轉換還款。
3. - 無損還款金額為該貨幣的現貨可用餘額與該貨幣的負債中的較小者。
4. - 如果你錯過了0分和30分的自動還款批次，你可以手動調接口進行還款。

### HTTP 請求 ​

POST /v5/spot-margin-trade/set-auto-repay-mode   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| currency | false | string | 幣名稱，僅限大寫. 若未指定 currency 參數，則所有幣種均啟用自動還款。 |
| autoRepayMode | true | string | 1 : 開啟 0 : 關閉 |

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
POST /v5/spot-margin-trade/set-auto-repay-mode HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1672299806626X-BAPI-RECV-WINDOW: 5000Content-Type: application/json{    "currency": "ETH",    "autoRepayMode":"1"}
```

 

```codeBlockLines_e6Vv

```

 

```codeBlockLines_e6Vv

```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "success",    "result": {        "data": [            {                "currency": "ETH",                "autoRepayMode": "1"            }        ]    },    "retExtInfo": {},    "time": 1766976677678}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例