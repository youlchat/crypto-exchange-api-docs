[跳至主要内容](#)

本頁導覽

查詢用户全站可交易產品的基礎配置規則信息

> 覆蓋範圍:  現貨 / USDT永續 / USDT交割 / USDC永續 / USDC交割 / 反向合約

警告

- 現貨不支持翻頁，因此 limit , cusor 無效
- 托管子账户不支持查询
- 在極端市場波動期間, 此介面可能會出現延遲增加或資料傳遞暫時延遲的情況
- maxLimitOrderQty , maxMarketOrderQty , postOnlyMaxLimitOrderSize 欄位會於每月 3 日與 17 日（UTC+8 08:00）進行定期調整。請開發者勿假設上述欄位數值為固定不變，並應於系統設計時預留動態更新與重新讀取機制。

### HTTP請求 ​

GET /v5/account/instruments-info   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| category | true | string | 產品類型. spot , linear , inverse |
| symbol | false | string | 合約名稱 |
| limit | false | integer | 每頁數量限制. [ 1 , 200 ] . 默認: 200 |
| cursor | false | string | 游標，用於翻頁 |

### 響應參數 ​

- Linear/Inverse
- Spot

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| category | string | 產品類型 |
| nextPageCursor | string | 游標，用於翻頁 |
| list | array | Object |
| > symbol | string | 合約名稱 |
| > contractType | string | 合約類型 |
| > status | string | 合約狀態 |
| > baseCoin | string | 交易幣種 |
| > quoteCoin | string | 報價幣種 |
| > symbolType | string | 交易對所屬區域 |
| > launchTime | string | 發佈時間 (ms) |
| > deliveryTime | string | 交割時間 (ms) 交割合約交割時間 永續合約下架時間 |
| > deliveryFeeRate | string | 交割費率. 僅對交割合約有效 |
| > priceScale | string | 價格精度 |
| > leverageFilter | Object | 槓桿屬性 |
| >> minLeverage | string | 最小槓桿 |
| >> maxLeverage | string | 最大槓桿 |
| >> leverageStep | string | 修改槓桿的步長 |
| > priceFilter | Object | 價格屬性 |
| >> minPrice | string | 訂單最小價格 |
| >> maxPrice | string | 訂單最大價格 |
| >> tickSize | string | 修改價格的步長 |
| > lotSizeFilter | Object | 訂單數量屬性 |
| >> maxOrderQty | string | 單筆限價或PostOnly單最大下單量 |
| >> maxMktOrderQty | string | 單筆市價單最大下單量 |
| >> minOrderQty | string | 單筆訂單最小下單量 |
| >> qtyStep | string | 修改下單量的步長 |
| >> postOnlyMaxOrderQty | string | 廢棄, 請參照 maxOrderQty |
| >> minNotionalValue | string | 訂單最小名義價值 |
| > unifiedMarginTrade | boolean | 是否支持統一保證金交易 |
| > fundingInterval | integer | 資金費率結算週期 (分鐘) |
| > settleCoin | string | 結算幣種 |
| > copyTrading | string | 當前交易對是否支持帶單交易 |
| > upperFundingRate | string | 資金費率上限 |
| > lowerFundingRate | string | 資金費率下限 |
| > displayName | string | 網頁或APP端展示的USDC永續和交割合約的名稱 |
| > riskParameters | object | 限價單價格風控參數, 參讀該 公告內容 |
| >> priceLimitRatioX | string | 參數X |
| >> priceLimitRatioY | string | 參數Y |
| > isPreListing | boolean | 該合約是否為盤前合約 當盤前合約轉為正式合約後, 值將變成false |
| > preListingInfo | object | 如果isPreListing=false, preListingInfo=null 如果isPreListing=true, preListingInfo是object |
| >> curAuctionPhase | string | 當前的盤前階段 |
| >> phases | array<object> | 每個階段的時間信息 |
| >>> phase | string | 盤前交易階段 |
| >>> startTime | string | 該階段的開始時間戳(毫秒) |
| >>> endTime | string | 該階段的結束時間戳(毫秒) |
| >> auctionFeeInfo | object | 盤前交易手續費率信息 |
| >>> auctionFeeRate | string | 集合競價期間的手續費率 目前, 僅在連續競價期間才會產生手續費 |
| >>> takerFeeRate | string | 連續競價期間的吃單成交手續費率 |
| >>> makerFeeRate | string | 連續競價期間的掛單成交手續費率 |
| >> skipCallAuction | boolean | false , true 是否跳過集合競價階段 |
| > isPublicRpi | boolean | 是否公開給做市商進行 RPI true: 公開給做市商進行 RPI false: 没有公開給做市商進行 RPI |
| > myRpiPermission | boolean | 當前使用者是否有RPI權限 true: 有RPI權限 false: 没有有RPI權限 |

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| category | string | 產品類型 |
| list | array | Object |
| > symbol | string | 合約名稱 |
| > baseCoin | string | 交易幣種 |
| > quoteCoin | string | 報價幣種 |
| > innovation | string | 廢棄, 請參照 symbolType |
| > symbolType | string | 交易對所屬區域 |
| > xstockMultiplier | string | 股票代幣係數 僅適用於"symbolType"= xstocks 交易對  關係: 股票價格 = 代幣價格 / 係數; 股票數量 = 代幣數量 * 係數 默認值: "1" |
| > status | string | 合約狀態 |
| > marginTrading | string | 該幣對是否支持槓桿交易 該字段僅用於說明不同帳戶類型下某個幣對是否支持槓桿交易 您可能會遇到某個幣對支持槓桿交易, 但是不支持單邊買入或者賣出, 這種情況下您需要前往 查詢抵押品信息 (UTA) 確認目標幣種是否可借貸 |
| > stTag | string | 幣對是否存在 特殊處理(ST)標籤 . 0 : 否, 1 : 是 |
| > lotSizeFilter | Object | 數量屬性 |
| >> basePrecision | string | 交易幣種精度 |
| >> quotePrecision | string | 報價幣種精度 |
| >> minOrderQty | string | 單筆訂單最小下單量, 已廢棄, 不再檢查 minOrderQty ，而是檢查 minOrderAmt |
| >> maxOrderQty | string | 單筆訂單最大下單量, 已廢棄, 請基於訂單類型參考 maxLimitOrderQty , maxMarketOrderQty |
| >> minOrderAmt | string | 單筆訂單最小訂單額 |
| >> maxOrderAmt | string | 單筆訂單最大訂單額, 已廢棄, 不再檢查 maxOrderAmt ，而是檢查 maxLimitOrderQty 和 maxMarketOrderQty |
| >> maxLimitOrderQty | string | 單筆限價訂單最大下單量 |
| >> maxMarketOrderQty | string | 單筆市價訂單最大下單量 |
| >> postOnlyMaxLimitOrderSize | string | 被動委託(Post-Only)與零售價格優化(RPI)的最大限價單規模 |
| > priceFilter | Object | 價格屬性 |
| >> tickSize | string | 修改訂單的步長 |
| > riskParameters | Object | 限價單價格風控參數, 參讀該 公告內容 |
| >> priceLimitRatioX | string | 參數 X |
| >> priceLimitRatioY | string | 參數 Y |
| > isPublicRpi | boolean | 是否公開給做市商進行 RPI true: 公開給做市商進行 RPI false: 没有公開給做市商進行 RPI |
| > myRpiPermission | boolean | 當前使用者是否有RPI權限 true: 有RPI權限 false: 没有有RPI權限 |

---

### 請求示例 ​

- Linear
- Spot

- HTTP

```codeBlockLines_e6Vv
GET /v5/account/instruments-info?category=linear&symbol=1000000BABYDOGEUSDT HTTP/1.1Host: api-testnet.bybit.com
```

 

- HTTP

```codeBlockLines_e6Vv
GET /v5/account/instruments-info?category=spot&symbol=BTCUSDT HTTP/1.1Host: api-testnet.bybit.com
```

 

### 響應示例 ​

- Linear
- Spot

```codeBlockLines_e6Vv
// official USDT Perpetual instrument structure{    "retCode": 0,    "retMsg": "OK",    "result": {        "category": "linear",        "list": [            {                "symbol": "1000000BABYDOGEUSDT",                "contractType": "LinearPerpetual",                "status": "Trading",                "baseCoin": "1000000BABYDOGE",                "quoteCoin": "USDT",                "launchTime": "1718098044000",                "deliveryTime": "0",                "deliveryFeeRate": "",                "priceScale": "7",                "leverageFilter": {                    "minLeverage": "1",                    "maxLeverage": "25.00",                    "leverageStep": "0.01"                },                "priceFilter": {                    "minPrice": "0.0000001",                    "maxPrice": "1.9999998",                    "tickSize": "0.0000001"                },                "lotSizeFilter": {                    "maxOrderQty": "60000000",                    "minOrderQty": "100",                    "qtyStep": "100",                    "postOnlyMaxOrderQty": "60000000",                    "maxMktOrderQty": "12000000",                    "minNotionalValue": "5"                },                "unifiedMarginTrade": true,                "fundingInterval": 240,                "settleCoin": "USDT",                "copyTrading": "none",                "upperFundingRate": "0.02",                "lowerFundingRate": "-0.02",                "isPreListing": false,                "preListingInfo": null,                "riskParameters": {                    "priceLimitRatioX": "0.15",                    "priceLimitRatioY": "0.3"                },                "displayName": "",                "symbolType": "innovation",                "myRpiPermission": true,                "isPublicRpi": true            }        ],        "nextPageCursor": ""    },    "retExtInfo": {},    "time": 1760510800094}
```

 

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "OK",    "result": {        "category": "spot",        "list": [            {                "symbol": "BTCUSDT",                "baseCoin": "BTC",                "quoteCoin": "USDT",                "innovation": "0",                "status": "Trading",                "marginTrading": "utaOnly",                "stTag": "0",                "lotSizeFilter": {                    "basePrecision": "0.000001",                    "quotePrecision": "0.00000001",                    "minOrderQty": "0.000001",                    "maxOrderQty": "17000",                    "minOrderAmt": "5",                    "maxOrderAmt": "1999999999",                    "maxLimitOrderQty": "17000",                    "maxMarketOrderQty": "8500",                    "postOnlyMaxLimitOrderSize":"60000"                },                "priceFilter": {                    "tickSize": "0.01"                },                "riskParameters": {                    "priceLimitRatioX": "0.05",                    "priceLimitRatioY": "0.05"                },                "symbolType": "",                "isPublicRpi": true,                "myRpiPermission": true            }        ]    },    "retExtInfo": {},    "time": 1760682563907}
```

 

- HTTP請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例