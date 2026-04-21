[Skip to main content](#__docusaurus_skipToContent_fallback)

# Get Loan Coins

Copy Page

# Get Loan Coins

### Description ​

Get Loan Coins

### HTTP Request ​

- GET /api/v3/loan/coins
- Rate limit:  10/sec/UID
- Permission: UTA mgt. (read)

Request

```codeBlockLines_M058
curl "https://api.bitget.com/api/v3/loan/coins" \   -H "ACCESS-KEY:*******" \   -H "ACCESS-SIGN:*" \   -H "ACCESS-PASSPHRASE:*" \   -H "ACCESS-TIMESTAMP:1659076670000" \   -H "locale:en-US" \   -H "Content-Type: application/json" 
```

 

### Request Parameters ​

| Parameter | Type | Required | Comments |
| --- | --- | --- | --- |
| coin | String | No | Coin name |

Response

```codeBlockLines_M058
{  "code": "00000",  "msg": "success",  "requestTime": 1770092353766,  "data": {    "loanInfos": [      {        "coin": "USDT",        "hourRateFlexible": "0.00000349",        "rateFlexible": "0.0305",        "hourRate7D": "0.00000366",        "rate7D": "0.032024937",        "hourRate30D": "0.00000383",        "rate30D": "0.033549934",        "minBorrowAmount": "1",        "maxBorrowAmount": "20000000",        "minBorrowLimit": "1",        "maxBorrowLimit": "20000000"      }    ],    "pledgeInfos": [      {        "coin": "BGB",        "initRate": "0.65",        "supRate": "0.75",        "forceRate": "0.91",        "minPledgeAmount": "0",        "maxPledgeAmount": "400000"      }    ]  }}
```

 

### Response Parameters ​

| Parameter | Type | Comments |
| --- | --- | --- |
| loanInfos | Array | List of borrowable coins |
| > coin | String | Borrowable coin |
| > hourRateFlexible | String | Flexible hourly interest rate (percentage) |
| > rateFlexible | String | Flexible APR (annualized percentage) |
| > hourRate7D | String | 7-day fixed hourly interest rate (pct.) |
| > rate7D | Array | 7-day fixed APR (annualized percentage) |
| > hourRate30D | String | 30-day fixed hourly interest rate (pct.) |
| > rate30D | String | 30-day fixed APR (annualized percentage) |
| > minBorrowLimit | String | Minimum borrow limit (in USDT) |
| > maxBorrowLimit | String | Maximum borrow limit (in USDT) |
| > minBorrowAmount | String | Minimum borrow amount |
| > maxBorrowAmount | String | Maximum borrow amount |
| pledgeInfos | Array | List of collateralizable coins |
| > coin | String | Collateral coin |
| > initRate | String | Initial collateral ratio (percentage) |
| > supRate | String | Margin call (top-up) collateral ratio (pct.) |
| > forceRate | String | Liquidation collateral ratio (pct.) |
| > minPledgeAmount | String | Minimum collateral limit (in USDT) |
| > maxPledgeAmount | String | Maximum collateral limit (in USDT) |

### How was your Reading Experience with us?

★

★

★

★

★

Feedback