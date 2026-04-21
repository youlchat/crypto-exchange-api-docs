[Skip to main content](#__docusaurus_skipToContent_fallback)

# Get Recent Transactions

Frequency limit: 20 times/1s (IP)

### Description ​

Get the record of last 100 transactions

### HTTP Request ​

- GET /api/v2/mix/market/fills

Request Example

```codeBlockLines_M058
curl "https://api.bitget.com/api/v2/mix/market/fills?symbol=BTCUSDT&productType=usdt-futures"
```

 

### Request Parameters ​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| symbol | String | Yes | Trading pair |
| productType | String | Yes | Product type  USDT-FUTURES USDT-M Futures  COIN-FUTURES Coin-M Futures  USDC-FUTURES USDC-M Futures |
| limit | String | No | Number of queries: Default: 100, maximum: 100 |

Response Example

```codeBlockLines_M058
{    "code": "00000",    "data": [        {            "tradeId": "1",            "price": "29990.5",            "size": "0.0166",            "side": "sell",            "ts": "1627116776464",            "symbol": "BTCUSDT"        },        {            "tradeId": "2",            "price": "30007.0",            "size": "0.0166",            "side": "buy",            "ts": "1627116600875",            "symbol": "BTCUSDT"        }    ],    "msg": "success",    "requestTime": 1690313813709}
```

 

### Response Parameters ​

| Parameter | Type | Description |
| --- | --- | --- |
| > > tradeId | String | Transaction ID |
| > > price | String | Price |
| > > size | String | Quantity |
| > > side | String | Direction |
| > > ts | String | Milliseconds format of current data timestamp Unix, e.g. 1597026383085 |
| > > symbol | String | Trading Pair name e.g. ETHUSDT |

### How was your Reading Experience with us?

★

★

★

★

★

Feedback