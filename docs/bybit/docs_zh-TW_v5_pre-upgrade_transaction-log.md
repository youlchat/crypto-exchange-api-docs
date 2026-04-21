[跳至主要内容](#)

本頁導覽

查詢升級到統一帳戶之前USDC合約帳戶裡的交易日誌

信息

- USDC永續和期權僅支持查詢最近6個月的數據, 對於更老的數據, 請前往網頁端下載
- 通過category=linear, 查詢到在經典帳戶期間產生的USDC永續交易日誌數據
- 通過category=option, 查詢到在經典帳戶期間產生的期權交易日誌數據

### HTTP 請求 ​

GET /v5/pre-upgrade/account/transaction-log   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| category | true | string | 交易產品類型. linear : USDC永續, option : 期權 |
| baseCoin | false | string | 交易幣種. 例如： BTCUSDT 的 baseCoin 是 BTC |
| type | false | string | 交易日誌的類型 |
| startTime | false | integer | 開始時間戳 (毫秒) startTime 和 endTime都不傳入, 則默認返回最近7天的數據 startTime 和 endTime都傳入的話, 則確保endTime - startTime <= 7天 若只傳startTime，則查詢startTime和startTime+7天的數據 若只傳endTime，則查詢endTime-7天和endTime的數據 |
| endTime | false | integer | 結束時間戳 (毫秒) |
| limit | false | integer | 每頁數量, 最大50. 默認每頁20條 |
| cursor | false | string | 游標，用於翻頁 |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| list | array | Object |
| > symbol | string | 合約名稱 |
| > category | string | 產品類型 |
| > side | string | 方向. Buy , Sell , None |
| > transactionTime | string | 交易時間戳（毫秒） |
| > type | string | 類型 |
| > qty | string | 數量 |
| > size | string | 倉位 |
| > currency | string | USDC、USDT、BTC、ETH |
| > tradePrice | string | 交易價格 |
| > funding | string | 資金費用. 正數表示用戶收取xx資金費，負數表示用戶支出xx資金費 |
| > fee | string | 手續費，正數表示用戶付出xx手續費，負數表示返佣 |
| > cashFlow | string | 現金流 |
| > change | string | 變更 |
| > cashBalance | string | 餘額（當前幣種） |
| > feeRate | string | 對於type= TRADE , 則表示交易手續費率 對於type= SETTLEMENT , 則表示資金費率. 當side=Buy, feeRate=市場結算費率; 當side=Sell, feeRate=-市場結算費率 |
| > bonusChange | string | 體驗金的變化 |
| > tradeId | string | 交易id |
| > orderId | string | 訂單id |
| > orderLinkId | string | 用戶自定義訂單id |
| nextPageCursor | string | 游標，用於翻頁 |

### 請求示例 ​

- HTTP
- Python

```codeBlockLines_e6Vv
GET /v5/pre-upgrade/account/transaction-log?category=option HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1686808288265X-BAPI-RECV-WINDOW: 5000Content-Type: application/json
```

 

```codeBlockLines_e6Vv

```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "OK",    "result": {        "nextPageCursor": "21%3A0%2C21%3A0",        "list": [            {                "symbol": "ETH-14JUN23-1750-C",                "side": "Buy",                "funding": "",                "orderLinkId": "",                "orderId": "",                "fee": "0",                "change": "0",                "cashFlow": "0",                "transactionTime": "1686729604507",                "type": "DELIVERY",                "feeRate": "0",                "bonusChange": "",                "size": "0",                "qty": "0.5",                "cashBalance": "1001.1438885",                "currency": "USDC",                "category": "option",                "tradePrice": "1740.25036667",                "tradeId": ""            }        ]    },    "retExtInfo": {},    "time": 1686809006792}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例