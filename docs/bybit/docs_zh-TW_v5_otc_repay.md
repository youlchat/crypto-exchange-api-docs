[跳至主要内容](#)

本頁導覽

您可以透過调用此接口來償還机构借贷

信息

- 僅允許風險單元主UID調用此API. 要了解風險單元主UID, 可以參考請參考 查詢風險率 裏的 parentUid 字段.
- 還款為異步處理, 通常需要 2–3 分鐘完成.
- 在發起下一筆還款前，請先透過 查詢借貸訂單信息 確認還款狀態。請注意，還款紀錄會在 2–3 分鐘後才會出現在回傳結果中.

### HTTP 請求 ​

POST /v5/ins-loan/repay-loan   Copy
重要

1. - 請注意該接口僅限緊急時使用。確保您在要使用該接口還款前, 先跟客戶經理溝通
2. - 還款時，是從統一錢包中扣除本金金額，不包含利息。

### 請求參數 ​

| 參數 | 是否必須 | 類型 | 說明 |
| --- | --- | --- | --- |
| token | true | string | 還款幣種 |
| quantity | true | string | 還款金額 |

### 返回參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| repayOrderStatus | string | P : 處理中 |

### 請求示例 ​

```codeBlockLines_e6Vv
POST /v5/ins-loan/repay-loan HTTP/1.1Host: api-testnet.bybit.comX-BAPI-API-KEY: XXXXXX-BAPI-TIMESTAMP: 1767605784035X-BAPI-RECV-WINDOW: 5000X-BAPI-SIGN: XXXXXContent-Type: application/jsonContent-Length: 49{    "token": "USDT",    "quantity": "500000"}
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "success",    "result": {        "repayOrderStatus": "P"    },    "retExtInfo": {},    "time": 1767580441965}
```

 

- HTTP 請求
- 請求參數
- 返回參數
- 請求示例
- 響應示例