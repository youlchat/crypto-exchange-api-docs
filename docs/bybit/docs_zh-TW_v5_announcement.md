[跳至主要内容](#)

本頁導覽

### HTTP 請求 ​

GET /v5/announcements/index   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| locale | true | string | 公告語言標識 |
| type | false | string | 公告類型 |
| tag | false | string | 公告標籤 |
| page | false | integer | 分頁頁碼. 默認: 1 |
| limit | false | integer | 每頁數據限制. 默認: 20 |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| total | integer | 可查詢公告總署 |
| list | array | Object |
| > title | string | 公告標題 |
| > description | string | 公告描述 |
| > type | Object |  |
| >> title | string | 公告類型名稱，多語言 |
| >> key | string | 公告類型唯一鍵 |
| > tags | array < string > | 公告標籤 |
| > url | string | 公告鏈結 |
| > dateTimestamp | number | 作者填寫的時間戳 (毫秒) |
| > startDataTimestamp | number | 事件開始時間戳 (毫秒), 僅當 list.type.key == "latest_activities" 時有效 |
| > endDataTimestamp | number | 事件結束時間戳 (毫秒), 僅當 list.type.key == "latest_activities" 時有效 |
| > publishTime | number | 公告發出時間戳 (毫秒) |

---

### 請求示例 ​

- HTTP
- Python
- Java

```codeBlockLines_e6Vv
GET /v5/announcements/index?locale=en-US&limit=1 HTTP/1.1Host: api.bybit.com
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(testnet=True)print(session.get_announcement(    locale="en-US",    limit=1,))
```

 

```codeBlockLines_e6Vv
import com.bybit.api.client.domain.announcement.LanguageSymbol;import com.bybit.api.client.domain.market.request.MarketDataRequest;import com.bybit.api.client.service.BybitApiClientFactory;var client = BybitApiClientFactory.newInstance().newAsyncMarketDataRestClient();var announcementInfoRequest = MarketDataRequest.builder().locale(LanguageSymbol.EN_US).build();client.getAnnouncementInfo(announcementInfoRequest, System.out::println);
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "OK",    "result": {        "total": 569,        "list": [            {                "title": "Arbitrum(ARB) 即將上線：儲值 250 ARB 即賺 25 USDT，更可解鎖 150,000 USDT 獎池！",                "description": "好消息！ ARB 即將上線 Bybit 交易平台！",                "type": {                    "title": "新幣上線",                    "key": "new_crypto"                },                "tags": [                    "Spot",                    "Spot Listings"                ],                "url": "https://announcements.bybit.com/zh-TW/article/new-listing-arbitrum-arb-deposit-250-arb-to-earn-25-usdt-share-a-150-000-usdt-prize-pool--bltf662314c211a8616/",                "dateTimestamp": 1679045608000,                "startDateTimestamp": 1679564008000,                "endDateTimestamp": 1680255208000            }        ]    },    "retExtInfo": {},    "time": 1679416172335}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例