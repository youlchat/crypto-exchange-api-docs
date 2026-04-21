[跳至主要内容](#)

本頁導覽

查詢統一帳戶錢包裡指定幣種的可劃轉餘額

信息

資產可劃轉餘額計算公式：

1. - 使用 查詢錢包餘額 totalAvailableBalance 和該資產階梯質押率，反向計算資產可用金額 = X,
2. - 資產可劃轉餘額 = min(X, 資產現貨可提現餘額)

- 在全倉保證金模式下: 資產現貨可提現餘額 = asset wallet balance + min(unrealised pnl,0) + asset reservation - frozen + negative option value - bonus - Positive Option OrderIM + orderloss
- 在組合保證金模式下: 資產現貨可提現餘額 = asset wallet balance + min(unrealised pnl,0) + asset reservation - frozen  - max(bonus, Pm spot Hedged Balance) + orderloss + min(optionValue,0)

1. - 在極端市場波動期間, 此介面可能會出現延遲增加或資料傳遞暫時延遲的情況

### HTTP 請求 ​

GET /v5/account/withdrawal   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| coinName | true | string | 幣種名稱, 僅大寫. 支持最多20個幣種批量查詢, 用逗號分隔. BTC,SOL,USDT,USDC |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| availableWithdrawal | string | 請求中第一個幣種的可劃轉餘額 |
| availableWithdrawalMap | Object | 每個請求幣種的可劃轉餘額的對象。在映射中，鍵是請求的幣種，值是相應的金額(字符串)  例如, "availableWithdrawalMap":{"BTC":"4.54549050","SOL":"33.16713007","XRP":"10805.54548970","ETH":"17.76451865"} |

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
GET /v5/account/withdrawal?coinName=BTC,SOL,ETH,XRP HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1739861239242X-BAPI-RECV-WINDOW: 5000Content-Type: application/json
```

 

```codeBlockLines_e6Vv

```

 

```codeBlockLines_e6Vv

```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "OK",    "result": {        "availableWithdrawal": "4.54549050",        "availableWithdrawalMap": {            "BTC": "4.54549050",            "SOL": "33.16713007",            "XRP": "10805.54548970",            "ETH": "17.76451865"        }    },    "retExtInfo": {},    "time": 1739858984601}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例