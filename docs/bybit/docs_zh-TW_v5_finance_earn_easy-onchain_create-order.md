[跳至主要内容](#)

本頁導覽

信息

API key需要"理財""權限, 三方託管帳戶暫不支援

備註

在極端情況下，當相應代幣的市場需求極高，本金贖回可能會出現延遲，預計需要 48 小時處理完畢。鏈上賺幣產品的贖回可能需要幾天的時間才能完成。一旦發動贖回請求，不能被取消。

### HTTP 請求 ​

POST /v5/earn/place-order   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| category | true | string | FlexibleSaving , OnChain  備註 : 本期僅支持活期理財和鏈上賺幣 |
| orderType | true | string | 訂單類型 Stake , Redeem |
| accountType | true | string | 選擇帳戶類型 FUND , UNIFIED . OnChain 只支持FUND |
| amount | true | string | 質押數量需要滿足最小/最大質押額 質押和贖回需要滿足幣種精度要求 |
| coin | true | string | 幣種名稱 |
| productId | true | string | 產品ID |
| orderLinkId | true | string | 自定義訂單號, 同時用於冪等校驗 支持最長36位字符 30分鐘內無法使用相同的orderLinkId |
| redeemPositionId | false | string | 用戶需要贖回的持倉ID：只有非LST 產品需要在贖回時傳 |
| toAccountType | false | string | FUND , UNIFIED . 鏈上賺幣LST模式支持 FUND 和 UNIFIED （私人理財託管子帳戶僅支持 UNIFIED ）. 鏈上賺幣非LST模式僅支持 FUND |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| orderId | string | Order ID |
| orderLinkId | string | Order link ID |

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
POST /v5/earn/place-order HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1739936605822X-BAPI-RECV-WINDOW: 5000Content-Type: application/jsonContent-Length: 190{    "category": "FlexibleSaving",    "orderType": "Redeem",    "accountType": "FUND",    "amount": "0.35",    "coin": "BTC",    "productId": "430",    "orderLinkId": "btc-earn-001"}
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(    testnet=True,    api_key="xxxxxxxxxxxxxxxxxx",    api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",)print(session.stake_or_redeem(    category="FlexibleSaving",    orderType="Redeem",    accountType="FUND",    amount="0.35",    coin="BTC",    productId="430",    orderLinkId="btc-earn-001"))
```

 

```codeBlockLines_e6Vv

```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "",    "result": {        "orderId": "0572b030-6a0b-423f-88c4-b6ce31c0c82d",        "orderLinkId": "btc-earn-001"    },    "retExtInfo": {},    "time": 1739936607117}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例