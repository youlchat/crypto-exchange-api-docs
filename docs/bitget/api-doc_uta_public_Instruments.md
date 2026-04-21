[Skip to main content](#__docusaurus_skipToContent_fallback)

# Get Instruments

Copy Page

# Get Instruments

### Description ​

Query the specifications for online trading pair instruments.

### HTTP Request ​

- GET /api/v3/market/instruments
- Rate limit: 20/sec/IP

Request

```codeBlockLines_M058
curl "https://api.bitget.com/api/v3/market/instruments?category=USDT-FUTURES"  \
```

 

### Request Parameters ​

| Parameters | Type | Required | Description |
| --- | --- | --- | --- |
| category | String | Yes | Product type  SPOT Spot trading  MARGIN Margin trading  USDT-FUTURES USDT futures  COIN-FUTURES Coin-M futures  USDC-FUTURES USDC futures |
| symbol | String | No | Symbol name  e.g., BTCUSDT |

- Spot
- Futures
- Margin

Response

```codeBlockLines_M058
{  "code": "00000",  "msg": "success",  "requestTime": 1770531248742,  "data": [    {      "symbol": "BTCUSDT",      "category": "SPOT",      "baseCoin": "BTC",      "quoteCoin": "USDT",      "buyLimitPriceRatio": "0.02",      "sellLimitPriceRatio": "0.02",      "minOrderQty": "0.000001",      "maxOrderQty": "0",      "pricePrecision": "2",      "quantityPrecision": "6",      "quotePrecision": "8",      "minOrderAmount": "1",      "maxSymbolOrderNum": "",      "maxProductOrderNum": "400",      "status": "online",      "maintainTime": "",      "maxPositionNum": "200",      "symbolType": "crypto",      "launchTime": "1532454360000"    }  ]}
```

 

Response

```codeBlockLines_M058
{  "code": "00000",  "msg": "success",  "requestTime": 1770531054230,  "data": [    {      "symbol": "BTCUSDT",      "category": "USDT-FUTURES",      "baseCoin": "BTC",      "quoteCoin": "USDT",      "isRwa": "NO",      "buyLimitPriceRatio": "0.05",      "sellLimitPriceRatio": "0.05",      "feeRateUpRatio": "0.005",      "makerFeeRate": "0.0002",      "takerFeeRate": "0.0006",      "openCostUpRatio": "0.01",      "minOrderQty": "0.0001",      "maxOrderQty": "1200",      "pricePrecision": "1",      "quantityPrecision": "4",      "quotePrecision": "",      "priceMultiplier": "0.1",      "quantityMultiplier": "0.0001",      "type": "perpetual",      "minOrderAmount": "5",      "maxSymbolOrderNum": "",      "maxProductOrderNum": "400",      "maxPositionNum": "200",      "status": "online",      "offTime": "-1",      "limitOpenTime": "-1",      "deliveryTime": "",      "deliveryStartTime": "",      "deliveryPeriod": "",      "launchTime": "0",      "fundInterval": "8",      "minLeverage": "1",      "maxLeverage": "150",      "maintainTime": "",      "symbolType": "crypto",      "maxMarketOrderQty": "220"    }  ]}
```

 

Response

```codeBlockLines_M058
{  "code": "00000",  "msg": "success",  "requestTime": 1770531089306,  "data": [    {      "symbol": "ADAUSDT",      "category": "MARGIN",      "baseCoin": "ADA",      "quoteCoin": "USDT",      "buyLimitPriceRatio": "0.02",      "sellLimitPriceRatio": "0.02",      "minOrderQty": "0.001",      "maxOrderQty": "0",      "pricePrecision": "4",      "quantityPrecision": "3",      "quotePrecision": "7",      "minOrderAmount": "1",      "maxSymbolOrderNum": "",      "maxProductOrderNum": "400",      "maxPositionNum": "200",      "status": "online",      "maintainTime": "",      "isIsolatedBaseBorrowable": "YES",      "isIsolatedQuotedBorrowable": "YES",      "warningRiskRatio": "0.8",      "liquidationRiskRatio": "1",      "maxCrossedLeverage": "5",      "maxIsolatedLeverage": "10",      "userMinBorrow": "0.00000001",      "areaSymbol": "no",      "maxLeverage": "10",      "symbolType": "crypto",      "launchTime": null    }  ]}
```

 

### Response Parameters ​

| Parameters | Type | Description |
| --- | --- | --- |
| category | String | Product type  SPOT Spot trading  MARGIN Margin trading  USDT-FUTURES : USDT futures  COIN-FUTURES : Coin-M futures  USDC-FUTURES : USDC futures |
| symbol | String | Symbol name |
| isRwa | String | Is this an RWA Symbol  YES  NO |
| baseCoin | String | Base coin  e.g., BTC in BTCUSDT |
| quoteCoin | String | Quote coin  e.g., USDT in BTCUSDT |
| buyLimitPriceRatio | String | Buy price limit ratio  The ratio of the buy limit price to the market price, determining the maximum price at which a buy order will be placed |
| sellLimitPriceRatio | String | Sell price limit ratio  The ratio of the sell limit price to the market price, determining the minimum price at which a sell order will be placed |
| feeRateUpRatio | String | Fee markup ratio  The percentage by which the actual fee is increased relative to the base fee |
| openCostUpRatio | String | Opening cost markup ratio  The percentage by which the cost of opening a trading position is increased relative to the base or standard cost |
| minOrderQty | String | Minimum order quantity  This refers to the smallest allowable quantity for placing an order in terms of the base coin  Only applicable to futures trading, for spot/margin, please refer to Trading Rules . |
| maxOrderQty | String | Maximum order quantity for a single limit order  This refers to the largest allowable quantity for placing an order in terms of the base coin  Only applicable to futures trading, for spot/margin, please refer to Trading Rules .  A value of 0 indicates no limit. |
| minOrderAmount | String | Minimum order amount  This refers to the smallest allowable amount for placing an order in terms of the quote coin |
| pricePrecision | String | Price precision  The number of decimal places allowed for the price |
| quantityPrecision | String | Quantity precision  The number of decimal places allowed for the quantity |
| quotePrecision | String | Market order precision  The number of decimal places allowed for the price of the quote coin |
| priceMultiplier | String | Price multiplier  Used for futures orders, along with pricePrecision  Example: pricePrecision : 2 & priceMultiplier : 0.02  The order price must be a multiple of priceMultiplier and have two decimal places (e.g.,0.08, 1.14, 2.36) |
| quantityMultiplier | String | Quantity multiplier  Used for futures orders, along with quantityPrecision  Example: quantityPrecision : 2 & quantityMultiplier : 0.02  The order quantity must be a multiple of quantityMultiplier and have two decimal places  (e.g.,0.08, 1.14, 2.36) |
| type | String | Futures type  perpetual Perpetual  delivery Delivery |
| maxSymbolOrderNum | String | Maximum order number in terms of the trading pair |
| maxProductOrderNum | String | Maximum order number in terms of the product line |
| maxPositionNum | String | Maximum position number in terms of the trading pair |
| status | String | Trading pair status  listed Listed (not yet open)  online Normal  limit_open Restrict opening positions  limit_close Restrict closing positions  offline Delisted/under maintenance  restrictedAPI API restricted |
| offTime | String | Trading halt time.  If not configured, it returns: "" |
| limitOpenTime | String | Restricted open time  If not configured, it returns: ""; Other values indicate symbol is under/expected maintenance and trading is prohibited after a specified time |
| deliveryTime | String | Delivery time  Available only for deliveries |
| deliveryStartTime | String | Delivery start time  Available only for deliveries |
| deliveryPeriod | String | Delivery period  this_quarter This quarter  next_quarter Next quarter  Available only for deliveries |
| launchTime | String | Launch time  Unix millisecond timestamp indicating when the trading pair was launched |
| fundInterval | String | Funding Interval  1 Every 1 hour  8 Every 8 hours |
| minLeverage | String | Minimum leverage |
| maxLeverage | String | Maximum leverage |
| maintainTime | String | Maintenance time  If not configured, it returns: "" |
| isIsolatedBaseBorrowable | String | Base coin borrowable status  Available only for margin trading |
| isIsolatedQuotedBorrowable | String | Quote coin borrowable status  Available only for margin trading |
| warningRiskRatio | String | Warning risk ratio |
| liquidationRiskRatio | String | Liquidation risk ratio |
| maxCrossedLeverage | String | Maximum leverage for cross margin  Available only for margin trading |
| maxIsolatedLeverage | String | Maximum leverage for isolated margin  Available only for margin trading |
| userMinBorrow | String | Minimum borrowable amount  Available only for margin trading |
| areaSymbol | String | Area symbol  YES / NO  Available only for Spot trading  Only return this parameter for pairs where the value is YES . |
| makerFeeRate | String | Maker fee rate  In decimal form, e.g., 0.0002 represents 0.02% |
| takerFeeRate | String | Taker fee rate  In decimal form, e.g., 0.0002 represents 0.02% |
| maxMarketOrderQty | String | Maximum order quantity for a single market order  This refers to the largest allowable quantity for placing an order in terms of the base coin |
| symbolType | String | Symbol Types  crypto cryptocurrency  metal precious metals  stock stocks  commodity commodities |

### How was your Reading Experience with us?

★

★

★

★

★

Feedback