[Skip to main content](#__docusaurus_skipToContent_fallback)

# Get All Positions

Rate limit: 5 requests/sec/UID

### Description ​

Returns information about all current positions with the given productType

### HTTP Request ​

- GET /api/v2/mix/position/all-position

Request Example

```codeBlockLines_M058
curl "https://api.bitget.com/api/v2/mix/position/all-position?productType=USDT-FUTURES&marginCoin=USDT" \   -H "ACCESS-KEY:*******" \   -H "ACCESS-SIGN:*" \   -H "ACCESS-PASSPHRASE:*" \   -H "ACCESS-TIMESTAMP:1659076670000" \   -H "locale:en-US" \   -H "Content-Type: application/json" 
```

 

### Request Parameters ​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| productType | String | Yes | Product type  USDT-FUTURES USDT-M Futures  COIN-FUTURES Coin-M Futures  USDC-FUTURES USDC-M Futures |
| marginCoin | String | No | Margin coin, capitalized. e.g. USDT |

Response Example

```codeBlockLines_M058
{  "code": "00000",  "msg": "success",  "requestTime": 1767685381615,  "data": [    {      "marginCoin": "USDT",      "symbol": "BTCUSDT",      "holdSide": "short",      "openDelegateSize": "0",      "marginSize": "103.1894785714285715",      "available": "0.0155",      "locked": "0",      "total": "0.0155",      "leverage": "14",      "achievedProfits": "8.605233333333333",      "openPriceAvg": "88505.233333333333",      "marginMode": "crossed",      "posMode": "hedge_mode",      "unrealizedPL": "-72.8215833333333385",      "liquidationPrice": "5737867.8639926850760812",      "keepMarginRate": "0.004",      "markPrice": "93203.4",      "marginRatio": "0.0028541392311979",      "breakEvenPrice": "85283.0669339944416898",      "totalFee": "-56.8315381906",      "deductedFee": "0.92414181",      "grant": "",      "assetMode": "union",      "autoMargin": "off",      "takeProfit": "",      "stopLoss": "",      "takeProfitId": "",      "stopLossId": "",      "cTime": "1766103799183",      "uTime": "1767682800537"    }  ]}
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
| > achievedProfits | String | Realized PnL(exclude the funding fee and transaction fee) |
| > openPriceAvg | String | Average entry price |
| > marginMode | String | Margin mode  isolated : isolated margin  crossed : cross margin |
| > posMode | String | Position mode  one_way_mode positions in one-way mode  hedge_mode positions in hedge-mode |
| > unrealizedPL | String | Unrealized PnL |
| > liquidationPrice | String | Estimated liquidation price  If the value <= 0, it means the position is at low risk and there is no liquidation price at this time |
| > keepMarginRate | String | Tiered maintenance margin rate |
| > markPrice | String | Mark price |
| > marginRatio | String | Maintenance margin rate (MMR), 0.1 represents 10% |
| > breakEvenPrice | String | Position breakeven price |
| > totalFee | String | Funding fee, the accumulated value of funding fee during the position,The initial value is empty, indicating that no funding fee has been charged yet. |
| > takeProfit | String | Take profit price |
| > stopLoss | String | Stop loss price |
| > takeProfitId | String | Take profit order ID |
| > stopLossId | String | Stop loss order ID |
| > deductedFee | String | Deducted transaction fees: transaction fees deducted during the position |
| > cTime | String | Creation time, timestamp, milliseconds  The set is in descending order from the latest time. |
| > assetMode | String | single : single asset mode  union multi-Assets mode |
| > uTime | String | Last updated time, timestamp, milliseconds |
| > grant | String | Futures Airdrop Voucher Amount |

### How was your Reading Experience with us?

★

★

★

★

★

Feedback