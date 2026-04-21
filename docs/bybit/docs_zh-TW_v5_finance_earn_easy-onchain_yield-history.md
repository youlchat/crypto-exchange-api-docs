[跳至主要内容](#)

本頁導覽

您可以獲取過去3個月的收益歷史

信息

API key需要"理財""權限

### HTTP 請求 ​

GET /v5/earn/yield   Copy
### 請求參數 ​

| 參數名稱 | 必填 | 類型 | 說明 |
| --- | --- | --- | --- |
| category | true | string | FlexibleSaving , OnChain |
| productId | false | string | 產品 ID。 當 category=OnChain 時不支持傳入此參數 ，否則會報錯。 |
| startTime | false | integer | 開始時間戳 (ms) 如果未提供 startTime 和 endTime，默認返回最近 7 天的數據。 如果提供了 startTime 和 endTime，則結束時間與開始時間的差值必須小於或等於 7 天。 |
| endTime | false | integer | 結束時間戳 (ms) |
| limit | false | integer | 每頁數據大小限制. 範圍： [1, 100] 。默認值：50 |
| cursor | false | string | 游標，使用返回的 nextPageCursor 查詢下一頁的數據。 |

### 響應參數 ​

| 參數名稱 | 類型 | 說明 |
| --- | --- | --- |
| nextPageCursor | string | 游標，用於翻頁 |
| list | array |  |
| > productId | string | 產品 ID |
| > coin | string | 幣種名稱："BTC", "ETH" |
| > id | string | 唯一鍵（僅在同一用戶下保證唯一） |
| > amount | string | 收益金額。例如：10 |
| > yieldType | string | 收益類型： Normal ， Bonus （靈活僅支援 Normal ） |
| > distributionMode | string | 分配類型： Auto ， Manual ， Reinvest Auto ：每日自動分配 Manual ：用戶贖回時分配 Reinvest ：复投（尚不可用） |
| >effectiveStakingAmount | string | 有效持倉金額，例如：1000.00 |
| > orderId | string | 贖回訂單 UUID，对于 FlexibleSaving ,僅當 distribution_mode 為 Manual 時返回訂單 ID |
| > status | string | 訂單狀態： Pending ， Success ， Fail |
| > createdAt | string | 訂單創建時間 (ms)，例如：1684738540561 |

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
GET /v5/earn/yield?category=FlexibleSaving HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1739937044221X-BAPI-RECV-WINDOW: 5000Content-Type: application/json
```

 

```codeBlockLines_e6Vv

```

 

```codeBlockLines_e6Vv

```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "",    "result": {        "yield": [            {                "productId": "428",                "coin": "USDT",                "id": "1002096",                "amount": "0.0608",                "yieldType": "Normal",                "distributionMode": "Manual",                "effectiveStakingAmount": "1000",                "orderId": "05a7012d-c4d6-493a-8c6b-023a1038944a",                "status": "Success",                "createdAt": "1759993805000"            }        ],        "nextPageCursor": ""    },    "retExtInfo": {},    "time": 1759993815641}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例