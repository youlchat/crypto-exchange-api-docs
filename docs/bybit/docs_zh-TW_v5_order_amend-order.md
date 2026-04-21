[跳至主要内容](#)

本頁導覽

important

您只能修改那些 未成交 或者 部分成交 的訂單。

### HTTP請求 ​

POST /v5/order/amend   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| category | true | string | 產品類型 linear , inverse , spot , option |
| symbol | true | string | 合約名稱 |
| orderId | false | string | 訂單Id. orderId 和 orderLinkId 必傳其中一個 |
| orderLinkId | false | string | 用戶自定義訂單Id. orderId 和 orderLinkId 必傳其中一個 |
| orderIv | false | string | 隱含波動率. 僅 option 有效. 按照實際值傳入, e.g., 對於10%, 則傳入0.1 |
| triggerPrice | false | string | 對於期貨, 是條件單觸發價格參數. 若您希望市場價是要上升後觸發, 確保:  triggerPrice > 市場價格  否則, triggerPrice < 市場價格 對於現貨, 這是下止盈止損單或者條件單的觸發價格參數 |
| qty | false | string | 修改後的訂單數量. 若不修改，請不要傳該字段 |
| price | false | string | 修改後的訂單價格. 若不修改，請不要傳該字段 |
| tpslMode | false | string | 止盈止損模式 Full : 全部倉位止盈止損.  此時, tpOrderType或者slOrderType必須傳 Market Partial : 部分倉位止盈止損. 支持創建限價止盈止損. 注意: 創建限價止盈止損時, tpslMode 必傳 且為Partial 僅對 linear 和 inverse 有效 |
| takeProfit | false | string | 修改後的止盈價格. 當傳"0"時, 表示取消當前訂單上設置的止盈. 若不修改，請不要傳該字段 |
| stopLoss | false | string | 修改後的止損價格. 當傳"0"時, 表示取消當前訂單上設置的止損. 若不修改，請不要傳該字段 |
| tpTriggerBy | false | string | 止盈價格觸發類型. 若下單時未設置該值，則調用該接口修改止盈價格時，該字段 必傳 |
| slTriggerBy | false | string | 止損價格觸發類型. 若下單時未設置該值，則調用該接口修改止損價格時，該字段 必傳 |
| triggerBy | false | string | 觸發價格的觸發類型 |
| tpLimitPrice | false | string | 觸發止盈後轉換為限價單的價格  當且僅當原始訂單下單時創建的是部分止盈止損限價單, 本字段才有效 |
| slLimitPrice | false | string | 觸發止損後轉換為限價單的價格  當且僅當原始訂單下單時創建的是部分止盈止損限價單, 本字段才有效 |

信息

ack僅表示請求被成功接受. 請使用websocket-order推送來確認訂單狀態

[運行實例 >>](/docs/zh-TW/api-explorer/v5/trade/amend-order)
---

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| orderId | string | 訂單Id |
| orderLinkId | string | 用戶自定義訂單Id |

### 請求示例 ​

- HTTP
- Python
- Java
- .Net
- Node.js

```codeBlockLines_e6Vv
POST /v5/order/amend HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1672217108106X-BAPI-RECV-WINDOW: 5000Content-Type: application/json{    "category": "linear",    "symbol": "ETHPERP",    "orderLinkId": "linear-004",    "triggerPrice": "1145",    "qty": "0.15",    "price": "1050",    "takeProfit": "0",    "stopLoss": "0"}
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(    testnet=True,    api_key="xxxxxxxxxxxxxxxxxx",    api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",)print(session.amend_order(    category="linear",    symbol="ETHPERP",    orderLinkId="linear-004",    triggerPrice="1145",    qty="0.15",    price="1050",    takeProfit="0",    stopLoss="0",))
```

 

```codeBlockLines_e6Vv
import com.bybit.api.client.restApi.BybitApiTradeRestClient;import com.bybit.api.client.domain.*;import com.bybit.api.client.domain.trade.*;import com.bybit.api.client.service.BybitApiClientFactory;BybitApiClientFactory factory = BybitApiClientFactory.newInstance("YOUR_API_KEY", "YOUR_API_SECRET");BybitApiAsyncTradeRestClient client = factory.newAsyncTradeRestClient();var amendOrderRequest = TradeOrderRequest.builder().orderId("1523347543495541248").category(ProductType.LINEAR).symbol("XRPUSDT")                        .price("0.5")  // setting a new price, for example                        .qty("15")  // and a new quantity                        .build();var amendedOrder = client.amendOrder(amendOrderRequest);System.out.println(amendedOrder);
```

 

```codeBlockLines_e6Vv
using bybit.net.api.ApiServiceImp;using bybit.net.api.Models.Trade;BybitTradeService tradeService = new(apiKey: "xxxxxxxxxxxxxx", apiSecret: "xxxxxxxxxxxxxxxxxxxxx");var orderInfoString = await TradeService.AmendOrder(orderId: "1523347543495541248", category:Category.LINEAR, symbol: "XRPUSDT", price:"0.5", qty:"15");Console.WriteLine(orderInfoString);
```

 

```codeBlockLines_e6Vv
const { RestClientV5 } = require('bybit-api');const client = new RestClientV5({    testnet: true,    key: 'xxxxxxxxxxxxxxxxxx',    secret: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',});client    .amendOrder({        category: 'linear',        symbol: 'ETHPERP',        orderLinkId: 'linear-004',        triggerPrice: '1145',        qty: '0.15',        price: '1050',        takeProfit: '0',        stopLoss: '0',    })    .then((response) => {        console.log(response);    })    .catch((error) => {        console.error(error);    });
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "OK",    "result": {        "orderId": "c6f055d9-7f21-4079-913d-e6523a9cfffa",        "orderLinkId": "linear-004"    },    "retExtInfo": {},    "time": 1672217093461}
```

 

- HTTP請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例