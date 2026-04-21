[跳至主要内容](#)

本頁導覽

> 權限: "現貨"  頻率: 5次/秒

### HTTP 請求 ​

POST /v5/crypto-loan-common/max-loan   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| currency | true | string | 借款幣種 |
| collateralList | false | array < object > |  |
| > amount | true | string | 抵押品金額. 僅檢查資金錢包可用 |
| > ccy | true | string | 抵押品幣種. 當要傳入"collateralList"時, amount & ccy 兩個參數必填 |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| currency | string | 借款幣種 |
| maxLoan | string | 根據已抵押數額, 以及入參時是否新增抵押, 計算出最多可借金額 |
| notionalUsd | string | 美元價值 |
| remainingQuota | string | 該帳戶(母子帳戶共享)在平台上 剩餘 可借額度 |

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
POST /v5/crypto-loan-common/max-loan HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXXX-BAPI-API-KEY: XXXXXXX-BAPI-TIMESTAMP: 1768532512103X-BAPI-RECV-WINDOW: 5000Content-Type: application/jsonContent-Length: 208{    "currency": "BTC",    "collateralList": [        {            "ccy": "XRP",            "amount": "1000"        },        {            "ccy": "USDT",            "amount": "1000"        }    ]}
```

 

```codeBlockLines_e6Vv

```

 

```codeBlockLines_e6Vv

```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "ok",    "result": {        "currency": "BTC",        "maxLoan": "0.1722",        "notionalUsd": "16456.06",        "remainingQuota": "9999999.9421"    },    "retExtInfo": {},    "time": 1768533990031}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例