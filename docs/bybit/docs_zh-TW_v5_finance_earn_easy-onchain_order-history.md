[跳至主要内容](#)

本頁導覽

信息

API key需要"理財""權限

### HTTP 請求 ​

GET /v5/earn/order   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| category | true | string | FlexibleSaving , OnChain  備註 : 本期僅支持活期理財和鏈上賺幣 |
| orderId | false | string | 系統生成的訂單ID 對於category = OnChain , orderId和orderLinkId二者 必須 傳其一 如果都傳入, 確保二者是來自同一筆訂單, 否則返回空 |
| orderLinkId | false | string | 自定義訂單ID  備註 : 如果orderLinkId有復用, 則僅用orderLinkId查詢時, 總是返回最近的那筆訂單 |
| productId | false | string | 產品ID |
| startTime | false | integer | 開始時間戳 (毫秒) startTime 和 endTime都不傳入, 則默認返回最近7天的數據 startTime 和 endTime都傳入的話, 則確保endTime - startTime < = 7天 |
| endTime | false | integer | 結束時間戳 (毫秒) |
| limit | false | integer | 每頁數量限制. [ 1 , 100 ] . 默認: 50 |
| cursor | false | string | 游標，用於翻頁 |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| nextPageCursor | string | 游標，用於翻頁 |
| list | array | Object |
| > coin | string | 幣種名稱 |
| > orderValue | string | 質押/贖回數量 |
| > orderType | string | Redeem , Stake |
| > orderId | string | 系統生成的訂單ID |
| > orderLinkId | string | 自定義訂單ID |
| > status | string | 訂單狀態 Success , Fail , Pending |
| > createdAt | string | 訂單創建時間 (毫秒) |
| > productId | string | 產品ID |
| > updatedAt | string | 訂單更新時間 (毫秒) |
| > swapOrderValue | string | 到手金額. 僅適用於 LST OnChain |
| > estimateRedeemTime | string | 預計贖回時間 毫秒級（只有贖回訂單展示）. 僅適用於 OnChain |
| > estimateStakeTime | string | 預計質押時間 毫秒級（只有質押訂單展示）.僅適用於 OnChain |

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
GET /v5/earn/order?orderId=0572b030-6a0b-423f-88c4-b6ce31c0c82d&category=FlexibleSaving HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1739937044221X-BAPI-RECV-WINDOW: 5000Content-Type: application/json
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(    testnet=True,    api_key="xxxxxxxxxxxxxxxxxx",    api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",)print(session.get_stake_or_redemption_history(    category="FlexibleSaving",    orderId="0572b030-6a0b-423f-88c4-b6ce31c0c82d",))
```

 

```codeBlockLines_e6Vv

```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "",    "result": {        "list": [            {                "coin": "USDT",                "orderValue": "1000",                "orderType": "Stake",                "orderId": "ad98d473-4e17-46da-ab30-5563f62a97fa",                "orderLinkId": "",                "status": "Success",                "createdAt": "1759983689000",                "productId": "428",                "updatedAt": "1759983689000",                "swapOrderValue": "",                "estimateRedeemTime": "",                "estimateStakeTime": ""            }        ],        "nextPageCursor": ""    },    "retExtInfo": {},    "time": 1759983796197}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例