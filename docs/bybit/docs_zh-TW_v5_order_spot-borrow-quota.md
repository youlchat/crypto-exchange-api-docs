[跳至主要内容](#)

本頁導覽

可以查詢現貨幣幣交易以及槓桿交易時, 可用對應幣種的實時餘額

信息

- 在極端市場波動期間, 此介面可能會出現延遲增加或資料傳遞暫時延遲的情況

### HTTP請求 ​

GET /v5/order/spot-borrow-check   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| category | true | string | 產品類型 spot |
| symbol | true | string | 交易對名稱 |
| side | true | string | 交易方向. Buy , Sell |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| symbol | string | 交易對名稱 |
| side | string | 方向 |
| maxTradeQty | string | 最大可用於交易的交易幣種數量 若啟用了全倉槓桿且是槓桿幣對, 則返回現貨可用+最大可借貸數量 = min(平台單一用戶可借貸上限，UTA帳戶IMR MMR反推出來的最大可借，平台資金池可用額度) 否則, 僅代表現貨可用 最多支持4位小數 |
| maxTradeAmount | string | 最大可用於交易的報價幣種金額 若啟用了全倉槓桿且是槓桿幣對, 則返回現貨可用+最大可借貸數量 = min(平台單一用戶可借貸上限，UTA帳戶IMR MMR反推出來的最大可借，平台資金池可用額度) 否則, 僅代表現貨可用 最多支持8位小數 |
| spotMaxTradeQty | string | 無論是否開啟了槓桿, 這個字段表示交易幣種在幣幣交易下的可交易數量或者餘額 (不包含可借貸數量), 最多支持4位小數 |
| spotMaxTradeAmount | string | 無論是否開啟了槓桿, 這個字段表示報價幣種在幣幣交易下的可交易數量或者餘額 (不包含可借貸數量), 最多支持8位小數 |
| borrowCoin | string | 借貸幣種 |

[運行實例 >>](/docs/zh-TW/api-explorer/v5/trade/query-spot-quota)
---

### 請求示例 ​

- HTTP
- Python
- Java
- Node.js

```codeBlockLines_e6Vv
GET /v5/order/spot-borrow-check?category=spot&symbol=BTCUSDT&side=Buy HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1672228522214X-BAPI-RECV-WINDOW: 5000
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(    testnet=True,    api_key="xxxxxxxxxxxxxxxxxx",    api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",)print(session.get_borrow_quota(    category="spot",    symbol="BTCUSDT",    side="Buy",))
```

 

```codeBlockLines_e6Vv
import com.bybit.api.client.config.BybitApiConfig;import com.bybit.api.client.domain.trade.request.TradeOrderRequest;import com.bybit.api.client.domain.*;import com.bybit.api.client.domain.trade.*;import com.bybit.api.client.service.BybitApiClientFactory;var client = BybitApiClientFactory.newInstance("YOUR_API_KEY", "YOUR_API_SECRET", BybitApiConfig.TESTNET_DOMAIN).newTradeRestClient();var getBorrowQuotaRequest = TradeOrderRequest.builder().category(CategoryType.SPOT).symbol("BTCUSDT").side(Side.BUY).build();System.out.println(client.getBorrowQuota(getBorrowQuotaRequest));
```

 

```codeBlockLines_e6Vv
const { RestClientV5 } = require('bybit-api');const client = new RestClientV5({    testnet: true,    key: 'xxxxxxxxxxxxxxxxxx',    secret: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',});client    .getSpotBorrowCheck('BTCUSDT', 'Buy')    .then((response) => {        console.log(response);    })    .catch((error) => {        console.error(error);    });
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "OK",    "result": {        "symbol": "BTCUSDT",        "maxTradeQty": "6.6065",        "side": "Buy",        "spotMaxTradeAmount": "9004.75628594",        "maxTradeAmount": "218014.01330797",        "borrowCoin": "USDT",        "spotMaxTradeQty": "0.2728"    },    "retExtInfo": {},    "time": 1698895841534}
```

 

- HTTP請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例