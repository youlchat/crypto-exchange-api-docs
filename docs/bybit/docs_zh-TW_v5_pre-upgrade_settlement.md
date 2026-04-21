[跳至主要内容](#)

本頁導覽

查詢升級到統一帳戶之前發生的USDC永續的結算紀錄

信息

- 僅支持查詢最近6個月的數據, 對於更老的數據, 請前往網頁端下載
- 通過category=linear, 查詢到在經典帳戶期間產生的USDC永續結算數據

### HTTP 請求 ​

GET /v5/pre-upgrade/asset/settlement-record   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| category | true | string | 產品類型. linear |
| symbol | false | string | 合約名稱 |
| limit | false | integer | 每頁數量限制. [ 1 , 50 ] . 默認: 20 |
| cursor | false | string | 游標，用於翻頁 |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| category | string | 產品類型 |
| list | array | Object |
| > symbol | string | 合約名稱 |
| > side | string | Buy , Sell |
| > size | string | 倉位大小 |
| > sessionAvgPrice | string | 結算價格 |
| > markPrice | string | 標記價格 |
| > realisedPnl | string | 已實現盈虧 |
| > createdTime | string | 結算時間 (毫秒) |
| nextPageCursor | string | 游標，用於翻頁 |

### 請求示例 ​

- HTTP
- Python

```codeBlockLines_e6Vv
GET /v5/pre-upgrade/asset/settlement-record?category=linear&symbol=ETHPERP&limit=1 HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1686809850982X-BAPI-RECV-WINDOW: 5000Content-Type: application/json
```

 

```codeBlockLines_e6Vv

```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "OK",    "result": {        "nextPageCursor": "25%3A0%2C25%3A0",        "category": "linear",        "list": [            {                "realisedPnl": "45.76",                "symbol": "ETHPERP",                "side": "Sell",                "markPrice": "1668.44",                "size": "-0.5",                "createdTime": "1686787200000",                "sessionAvgPrice": "1668.41"            }        ]    },    "retExtInfo": {},    "time": 1686809851749}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例