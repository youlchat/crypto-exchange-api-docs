[跳至主要内容](#)

本頁導覽

獲取統一帳戶錢包餘額, 查詢各個幣種的資產信息. 默認不返回資產或負債為0的幣種信息。

信息

- 在UTA手動借貸新邏輯下，現貨負債對應的 spotBorrow , 請詳見 公告 .
- 舊 walletBalance = 新 walletBalance - spotBorrow
- 在極端市場波動期間, 此介面可能會出現延遲增加或資料傳遞暫時延遲的情況

### HTTP 請求 ​

GET /v5/account/wallet-balance   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| accountType | true | string | 帳戶類型 UNIFIED 要查詢資金帳戶餘額, 可以使用這個 接口 |
| coin | false | string | 幣種名稱 不傳則返回非零資產信息 可以傳多個幣進行查詢，以逗號分隔, USDT,USDC |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| list | array | Object |
| > accountType | string | 帳戶類型 |
| > accountIMRate | string | 帳戶初始保證金率 您可以參考該 鏈結 了解統一帳戶下字段含義和計算方式 下面所有帳戶維度的字段都不適用於逐倉模式 |
| > accountMMRate | string | 帳戶維持保證金率 |
| > totalEquity | string | 總凈值為賬戶中每個幣種資產凈值的法幣估值之和 (USD): ∑Asset Equity By USD value of each asset |
| > totalWalletBalance | string | 賬戶維度換算成usd的錢包餘額: ∑Asset Wallet Balance By USD value of each asset |
| > totalMarginBalance | string | 賬戶維度換算成usd的保證金餘額: totalWalletBalance + totalPerpUPL |
| > totalAvailableBalance | string | 賬戶維度換算成usd的可用餘額: 全倉保證金: totalMarginBalance - Haircut - totalInitialMargin. 組合保證金: total Equity - Haircut - totalInitialMargin |
| > totalPerpUPL | string | 賬戶維度換算成usd的永續和USDC交割合約的浮動盈虧: ∑Each perp and USDC Futures upl by base coin |
| > totalInitialMargin | string | 賬戶維度換算成usd的總初始保證金: ∑Asset Total Initial Margin Base Coin |
| > totalMaintenanceMargin | string | 賬戶維度換算成usd的總維持保證金: ∑Asset Total Maintenance Margin Base Coin |
| > accountIMRateByMp | string | 可 忽略 , 可以使用 accountIMRate , 算法和值保持一致 |
| > accountMMRateByMp | string | 可 忽略 , 可以使用 accountMMRate , 算法和值保持一致 |
| > totalInitialMarginByMp | string | 可 忽略 , 可以使用 totalInitialMargin , 算法和值保持一致 |
| > totalMaintenanceMarginByMp | string | 可 忽略 , 可以使用 totalMaintenanceMargin , 算法和值保持一致 |
| > accountLTV | string | 廢棄 字段 |
| > coin | arrays | 幣種列表 |
| >> coin | string | 幣種名稱，例如 BTC, ETH, USDT, USDC |
| >> equity | string | 當前幣種的資產淨值. Asset Equity = Asset Wallet Balance + Asset Perp UPL + Asset Future UPL + Asset Option Value = walletBalance - spotBorrow + unrealisedPnl + Asset Option Value |
| >> usdValue | string | 當前幣種折算成 usd 的價值 |
| >> walletBalance | string | 當前幣種的錢包餘額 |
| >> locked | string | 現貨掛單凍結金額 |
| >> spotHedgingQty | string | 用於組合保證金(PM)現貨對衝的數量, 截斷至8為小數, 默認為0 |
| >> borrowAmount | string | 當前幣種的已用借貸額度 = 現貨負債 + 合約浮虧導致借幣產生的借幣負債 |
| >> accruedInterest | string | 當前幣種的預計要在下一個利息週期收取的利息金額 |
| >> totalOrderIM | string | 以當前幣種結算的訂單委託預佔用保證金. 組合保證金模式下，該字段返回空字符串 |
| >> totalPositionIM | string | 以當前幣種結算的所有倉位起始保證金求和 + 所有倉位的預佔用平倉手續費. 組合保證金模式下，該字段返回空字符串 |
| >> totalPositionMM | string | 以當前幣種結算的所有倉位維持保證金求和. 組合保證金模式下，該字段返回空字符串 |
| >> unrealisedPnl | string | 以當前幣種結算的所有倉位的未結盈虧之和 |
| >> cumRealisedPnl | string | 以當前幣種結算的所有倉位的累計已結盈虧之和 |
| >> bonus | string | 體驗金 |
| >> marginCollateral | boolean | 是否可作為保證金抵押幣種(平台維度), true : 是. false : 否 當marginCollateral=false時, 則collateralSwitch無意義 |
| >> collateralSwitch | boolean | 用戶是否開啟保證金幣種抵押(用戶維度), true : 是. false : 否 僅當marginCollateral=true時, 才能主動選擇開關抵押 |
| >> spotBorrow | string | 現貨槓桿交易借入金額以及手工借貸金額（不包含現貨槓桿活躍訂單借入金額）。現貨負債對應的 spotBorrow , 請詳見 公告 . |
| >> free | string | 廢棄 , 不再有現貨錢包 |
| >> availableToWithdraw | string | 該字段從2025年1月9日起已經 廢棄 可劃轉餘額: 可以使用 查詢可劃轉餘額(统一账户) 或 查詢賬戶所有幣種余額 合約可用餘額:  逐倉 : walletBalance - totalPositionIM - totalOrderIM - locked - bonus  全倉/組合保證金 : 使用字段 totalAvailableBalance (USD), 但需要通過index price来轉換成對應幣種的可用餘額 現貨(槓桿)可用餘額: 可以使用 查詢用戶可用額度 (現貨) |
| >> availableToBorrow | string | 廢棄 , 由於母子共享借貸限額, 總是返回 "" . 請通過 查詢抵押品信息 接口查詢 availableToBorrow |

[運行實例 >>](/docs/zh-TW/api-explorer/v5/account/wallet)
---

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
GET /v5/account/wallet-balance?accountType=UNIFIED&coin=BTC HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1672125440406X-BAPI-RECV-WINDOW: 5000
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(    testnet=True,    api_key="xxxxxxxxxxxxxxxxxx",    api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",)print(session.get_wallet_balance(    accountType="UNIFIED",    coin="BTC",))
```

 

```codeBlockLines_e6Vv
const { RestClientV5 } = require('bybit-api');    const client = new RestClientV5({    testnet: true,    key: 'xxxxxxxxxxxxxxxxxx',    secret: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',});client    .getWalletBalance({        accountType: 'UNIFIED',        coin: 'BTC',    })    .then((response) => {        console.log(response);    })    .catch((error) => {        console.error(error);    });
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "OK",    "result": {        "list": [            {                "totalEquity": "18070.32797922",                "accountIMRate": "0.0101",                "accountIMRateByMp": "0.0101",                "totalMarginBalance": "18070.32797922",                "totalInitialMargin": "182.60183684",                "totalInitialMarginByMp": "182.60183684",                "accountType": "UNIFIED",                "totalAvailableBalance": "17887.72614237",                "accountMMRate": "0",                "accountMMRateByMp": "0",                "totalPerpUPL": "-0.11001349",                "totalWalletBalance": "18070.43799271",                "accountLTV": "0.017",                "totalMaintenanceMargin": "0.38106773",                "totalMaintenanceMarginByMp": "0.38106773",                "coin": [                    {                        "availableToBorrow": "3",                        "bonus": "0",                        "accruedInterest": "0",                        "availableToWithdraw": "0",                        "totalOrderIM": "0",                        "equity": "0",                        "totalPositionMM": "0",                        "usdValue": "0",                        "spotHedgingQty": "0.01592413",                        "unrealisedPnl": "0",                        "collateralSwitch": true,                        "borrowAmount": "0.0",                        "totalPositionIM": "0",                        "walletBalance": "0",                        "cumRealisedPnl": "0",                        "locked": "0",                        "marginCollateral": true,                        "coin": "BTC",                        "spotBorrow": "0"                    }                ]            }        ]    },    "retExtInfo": {},    "time": 1672125441042}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例