[跳至主要内容](#)

本頁導覽

危險

該接口已經廢棄, 請使用 查詢經紀商返佣信息

信息

- 使用經紀商的母帳戶進行查詢
- 支持查詢過去6個月的數據
- startTime & endTime 兩個入参, 要麼同時輸入, 要麼都不輸入

### HTTP 請求 ​

GET /v5/broker/earning-record   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| bizType | false | string | 業務類型. SPOT , DERIVATIVES , OPTIONS |
| startTime | false | integer | 開始時間戳 (毫秒) |
| endTime | false | integer | 結束時間戳 (毫秒) |
| limit | false | integer | 每頁數量限制. [ 1 , 1000 ] . 默認: 1000 |
| cursor | false | string | 游標，用於翻頁 |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| list | array | Object |
| > userId | string | uid |
| > bizType | string | 業務類型 |
| > symbol | string | 合約名稱 |
| > coin | string | 幣種名稱. 即 earning 的單位 |
| > earning | string | 佣金 |
| > orderId | string | 訂單ID |
| > execTime | string | 成交時間戳 (毫秒) |
| nextPageCursor | string | 游標，用於翻頁 |

### 請求示例 ​

- HTTP
- Python

```codeBlockLines_e6Vv
GET /v5/broker/earning-record?bizType=SPOT&startTime=1686240000000&endTime=1686326400000&limit=1 HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1686708862669X-BAPI-RECV-WINDOW: 5000Content-Type: application/json
```

 

```codeBlockLines_e6Vv

```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "success",    "result": {        "list": [            {                "userId": "xxxx",                "bizType": "SPOT",                "symbol": "BTCUSDT",                "coin": "BTC",                "earning": "0.000015",                "orderId": "1531607271849858304",                "execTime": "1686306035957"            }        ],        "nextPageCursor": "0%2C1"    },    "retExtInfo": {},    "time": 1686708863283}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例