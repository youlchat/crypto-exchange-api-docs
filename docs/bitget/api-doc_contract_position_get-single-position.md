[Skip to main content](#__docusaurus_skipToContent_fallback)

# Get Single Position

Rate limit: 10 requests/sec/UID

### Description ​

Returns position information of a single symbol, response including estimated liquidation price.

### HTTP Request ​

- GET /api/v2/mix/position/single-position

Request Example

```codeBlockLines_M058
curl "https://api.bitget.com/api/v2/mix/position/single-position?symbol=BTCUSDT&productType=USDT-FUTURES&marginCoin=USDT" \   -H "ACCESS-KEY:*******" \   -H "ACCESS-SIGN:*" \   -H "ACCESS-PASSPHRASE:*" \   -H "ACCESS-TIMESTAMP:1659076670000" \   -H "locale:en-US" \   -H "Content-Type: application/json" 
```

 

### Request Parameters ​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| productType | String | Yes | Product type  USDT-FUTURES USDT-M Futures  COIN-FUTURES Coin-M Futures  USDC-FUTURES USDC-M Futures |
| symbol | String | Yes | Trading pair, e.g. BTCUSDT |
| marginCoin | String | Yes | Margin coin, capitalized, e.g. USDT |

Response Example

```codeBlockLines_M058
{  "code": "00000",  "msg": "success",  "requestTime": 1768195413808,  "data": [    {      "marginCoin": "USDT",      "symbol": "BTCUSDT",      "holdSide": "short",      "openDelegateSize": "0",      "marginSize": "32.9182142857142858",      "available": "0.005",      "locked": "0",      "total": "0.005",      "leverage": "14",      "achievedProfits": "-48.1989666666666705",      "openPriceAvg": "88505.233333333333",      "marginMode": "crossed",      "posMode": "hedge_mode",      "unrealizedPL": "-18.328833333333335",      "liquidationPrice": "17288450.450983311758416",      "keepMarginRate": "0.004",      "markPrice": "92171",      "marginRatio": "0.0030244464835655",      "breakEvenPrice": "67274.9159193683778732",      "totalFee": "-56.2349883554",      "deductedFee": "1.5158073",      "grant": "",      "assetMode": "union",      "autoMargin": "off",      "takeProfit": null,      "stopLoss": null,      "takeProfitId": null,      "stopLossId": null,      "cTime": "1766103799183",      "uTime": "1768194000530"    }  ]}
```

 

### Response Parameters ​

| Parameter | Type | Description |
| --- | --- | --- |
| > symbol | String | Trading pair name |
| > marginCoin | String | Margin coin |
| > holdSide | String | Position direction  long : long position  short : short position |
| > openDelegateSize | String | Amount to be filled of the current order (base coin) |
| > marginSize | String | Margin amount (margin coin) |
| > available | String | Available amount for positions (base currency) |
| > locked | String | Frozen amount in the position (base currency) |
| > total | String | Total amount of all positions (available amount + locked amount) |
| > leverage | String | Leverage |
| > achievedProfits | String | Realized PnL(exclude funding fee and transaction fee) |
| > openPriceAvg | String | Average entry price |
| > marginMode | String | Margin mode  isolated : isolated margin  crossed : cross margin |
| > posMode | String | Position mode  one_way_mode : positions in one-way mode  hedge_mode : positions in hedge-mode |
| > unrealizedPL | String | Unrealized PnL |
| > liquidationPrice | String | Estimated liquidation price  If the value <= 0, it means the position is at low risk and there is no liquidation price at this time |
| > keepMarginRate | String | Tiered maintenance margin rate |
| > markPrice | String | Mark price |
| > marginRatio | String | Maintenance margin rate (MMR), 0.1 represents 10% |
| > breakEvenPrice | String | Position breakeven price |
| > totalFee | String | Funding fee, the accumulated value of funding fee during the position,The initial value is empty, indicating that no funding fee has been charged yet. |
| > deductedFee | String | Deducted transaction fees: transaction fees deducted during the position |
| > cTime | String | Creation time, timestamp, milliseconds |
| > assetMode | String | single : single asset mode  union multi-Assets mode |
| > uTime | String | Last updated time, timestamp, milliseconds |
| > autoMargin | String | Auto Margin  on Auto Margin Call  off No Auto Margin Call |
| > grant | String | Futures Airdrop Voucher Amount |
| > takeProfit | String | Take profit price |
| > stopLoss | String | Stop loss price |
| > takeProfitId | String | Take profit order ID |
| > stopLossId | String | Stop loss order ID |

### How was your Reading Experience with us?

★

★

★

★

★

Feedback