[跳至主要内容](#)

本頁導覽

執行買入交易，使用支付代幣（如 USDT/USDC）購買鏈上代幣。

信息

- 必須先調用 獲取交易報價 以獲取有效報價
- 必須向用戶展示報價詳情並獲得明確確認後，才能調用此接口
- quoteData 、 correctingCode 和 gas 必須原樣傳入來自報價接口的返回值
- 200 響應僅為確認回執 — 請使用 查詢訂單列表 確認最終訂單狀態
- 基於 quoteDataId 的冪等性 — 重複提交將返回相同訂單號
- 鏈上確認通常需要 10–60 秒

### HTTP 請求 ​

POST /v5/alpha/trade/purchase   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| fromTokenCode | true | string | 支付代幣代碼（ CEX_<id> ），如 USDT 對應 CEX_1 ，須與報價請求一致 |
| fromTokenAmount | true | string | 支付數量（正數小數字符串），須與報價請求一致 |
| toTokenCode | true | string | 目標鏈上代幣代碼（ DEX_<id> ），如 DEX_123 ，須與報價請求一致 |
| slippage | true | string | 滑點容忍度（小數形式）。 0.005 = 0.5%， 0.01 = 1%， 0.05 = 5% |
| quoteData | true | string | Base64 編碼的報價數據。必須原樣傳入來自 /quote 的返回值 |
| gas | true | string | 預估 Gas 費用。必須原樣傳入來自 /quote 的返回值 |
| quoteMode | true | integer | 報價模式，須與 /quote 請求一致。 0 : 自動， 1 : 價格優先， 2 : 成功率優先 |
| correctingCode | true | string | 數據完整性 MD5 校驗碼。必須原樣傳入來自 /quote 的返回值 |
| tenant | false | string | 可選的租戶標識符 |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| orderNo | string | 系統生成的訂單號，可通過 查詢訂單列表 查詢訂單狀態 |

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
POST /v5/alpha/trade/purchase HTTP/1.1Host: api.bybit.comX-BAPI-SIGN: XXXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1704067200000X-BAPI-RECV-WINDOW: 5000Content-Type: application/json{    "fromTokenCode": "CEX_1",    "fromTokenAmount": "100",    "toTokenCode": "DEX_123",    "slippage": "0.01",    "quoteData": "eyJhbGciOiJIUzI1NiJ9...",    "gas": "0.0003",    "quoteMode": 0,    "correctingCode": "a1b2c3d4e5f6"}
```

 

```codeBlockLines_e6Vv

```

 

```codeBlockLines_e6Vv

```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "OK",    "result": {        "orderNo": "ORD_20240101_001"    },    "retExtInfo": {},    "time": 1704067200000}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例