[跳至主要内容](#)

本頁導覽

訂閱錢包數據推送

Topic: wallet

信息

- 在訂閱成功後不會立馬推送快照數據, 只有當餘額發生變化時, 才會觸發推送
- 浮動盈虧的變化不會觸發推送

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| id | string | 消息id |
| topic | string | Topic名 |
| creationTime | number | 消息數據創建時間 |
| data | array | Object |
| > accountType | string | 帳戶類型 UNIFIED |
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
| > coin | array | Object. 幣種列表 |
| >> coin | string | 幣種名稱，例如 BTC, ETH, USDT, USDC |
| >> equity | string | 當前幣種的資產淨值: Asset Equity = Asset Wallet Balance + Asset Perp UPL + Asset Future UPL + Asset Option Value = walletBalance - spotBorrow + unrealisedPnl + Asset Option Value |
| >> usdValue | string | 當前幣種折算成 usd 的價值, 如果該幣種不能作為保證金的抵押品, 則該數值為0 |
| >> walletBalance | string | 當前幣種的錢包餘額 = 現貨負債 + 合約浮虧導致借幣產生的借幣負債 |
| >> locked | string | 現貨掛單凍結金額 |
| >> spotHedgingQty | string | 用於組合保證金(PM)現貨對衝的數量, 截斷至8為小數, 默認為0 |
| >> borrowAmount | string | 當前幣種的已用借貸額度 |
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

### 訂閱示例 ​

```codeBlockLines_e6Vv
{    "op": "subscribe",    "args": [        "wallet"    ]}
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import WebSocketfrom time import sleepws = WebSocket(    testnet=True,    channel_type="private",    api_key="xxxxxxxxxxxxxxxxxx",    api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",)def handle_message(message):    print(message)ws.wallet_stream(callback=handle_message)while True:    sleep(1)
```

 

### 推送示例 ​

```codeBlockLines_e6Vv
{    "id": "592324d2bce751-ad38-48eb-8f42-4671d1fb4d4e",    "topic": "wallet",    "creationTime": 1700034722104,    "data": [        {            "accountIMRate": "0",            "accountIMRateByMp": "0",            "accountMMRate": "0",            "accountMMRateByMp": "0",            "totalEquity": "10262.91335023",            "totalWalletBalance": "9684.46297164",            "totalMarginBalance": "9684.46297164",            "totalAvailableBalance": "9556.6056555",            "totalPerpUPL": "0",            "totalInitialMargin": "0",            "totalInitialMarginByMp": "0",            "totalMaintenanceMargin": "0",            "totalMaintenanceMarginByMp": "0",            "coin": [                {                    "coin": "BTC",                    "equity": "0.00102964",                    "usdValue": "36.70759517",                    "walletBalance": "0.00102964",                    "availableToWithdraw": "0.00102964",                    "availableToBorrow": "",                    "borrowAmount": "0",                    "accruedInterest": "0",                    "totalOrderIM": "",                    "totalPositionIM": "",                    "totalPositionMM": "",                    "unrealisedPnl": "0",                    "cumRealisedPnl": "-0.00000973",                    "bonus": "0",                    "collateralSwitch": true,                    "marginCollateral": true,                    "locked": "0",                    "spotHedgingQty": "0.01592413"                }            ],            "accountLTV": "0",            "accountType": "UNIFIED"        }    ]}
```

 

- 響應參數
- 訂閱示例
- 推送示例