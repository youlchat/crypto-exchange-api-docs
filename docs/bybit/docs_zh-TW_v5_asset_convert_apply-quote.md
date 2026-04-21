[跳至主要内容](#)

本頁導覽

### HTTP 請求 ​

POST /v5/asset/exchange/quote-apply   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| accountType | true | string | 帳戶類型 |
| fromCoin | true | string | 兌出幣種 |
| toCoin | true | string | 兌入幣種 |
| requestCoin | true | string | 請求報價幣種, 和兌出幣種保持一致 未來, 可能會支援requestCoin=兌入幣種 |
| requestAmount | true | string | 請求報價幣種數量 |
| fromCoinType | false | string | crypto |
| toCoinType | false | string | crypto |
| paramType | false | string | opFrom , 主要用於API broker |
| paramValue | false | string | Broker ID, 主要用於API broker |
| requestId | false | string | 自定義的請求ID 最長不超過36位的字符串 一般來說該字段無用, 可用於內部追蹤這次報價請求 |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| quoteTxId | string | 報價單號. 由系統生成, 用於後面的確認報價和查詢 |
| exchangeRate | string | 兌換率 |
| fromCoin | string | 兌出幣種 |
| fromCoinType | string | 兌出幣種類型. crypto |
| toCoin | string | 兌入幣種 |
| toCoinType | string | 兌入幣種類型. crypto |
| fromAmount | string | 兌出幣種數量 |
| toAmount | string | 兌入幣種數量 |
| expiredTime | string | 報價單過期的時間戳(有效期為15秒) |
| requestId | string | 自定義請求ID |
| extTaxAndFee | array | 合規相關字段. 目前返回一個空數組，將來可能會用到 |

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
POST /v5/asset/exchange/quote-apply HTTP/1.1Host: api-testnet.bybit.comX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1720071077014X-BAPI-RECV-WINDOW: 5000X-BAPI-SIGN: XXXXXXContent-Type: application/jsonContent-Length: 172{    "requestId": "test-00002",    "fromCoin": "ETH",    "toCoin": "BTC",    "accountType": "eb_convert_funding",    "requestCoin": "ETH",    "requestAmount": "0.1",    "paramType": "opFrom",    "paramValue": "broker-id-001"}
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(    testnet=True,    api_key="xxxxxxxxxxxxxxxxxx",    api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",)print(session.request_a_quote(    requestId="test-00002",    fromCoin="ETH",    toCoin="BTC",    accountType="eb_convert_funding",    requestCoin="ETH",    requestAmount="0.1",    paramType="opFrom",    paramValue="broker-id-001",))
```

 

```codeBlockLines_e6Vv
const { RestClientV5 } = require('bybit-api');const client = new RestClientV5({  testnet: true,  key: 'xxxxxxxxxxxxxxxxxx',  secret: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',});client  .requestConvertQuote({    requestId: 'test-00002',    fromCoin: 'ETH',    toCoin: 'BTC',    accountType: 'eb_convert_funding',    requestCoin: 'ETH',    requestAmount: '0.1',  })  .then((response) => {    console.log(response);  })  .catch((error) => {    console.error(error);  });
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "ok",    "result": {        "quoteTxId": "10100108106409340067234418688",        "exchangeRate": "0.053517914861880000",        "fromCoin": "ETH",        "fromCoinType": "crypto",        "toCoin": "BTC",        "toCoinType": "crypto",        "fromAmount": "0.1",        "toAmount": "0.005351791486188000",        "expiredTime": "1720071092225",        "requestId": "test-00002",        "extTaxAndFee":[]    },    "retExtInfo": {},    "time": 1720071077265}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例