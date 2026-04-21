[跳至主要内容](#)

本頁導覽

查詢可存入幣種的基本信息

信息

所有 v5/lending 的接口都需要 現貨 權限

### HTTP 請求 ​

GET /v5/lending/info   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| coin | false | string | 幣種名稱 |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| list | array | Object |
| > coin | string | 幣種名稱 |
| > maxRedeemQty | string | 單用戶每天最大可贖回數量 (0 - 24 UTC) |
| > minPurchaseQty | string | 單筆最小存入數量 |
| > precision | string | 精度 |
| > rate | string | 年化利率. 比如: 返回0.0002 表示 0.02% |
| > loanToPoolRatio | string | 資金使用率. e.g. 0.0004 means 0.04% |
| > actualApy | string | 實際年化利率 |

### 請求示例 ​

```codeBlockLines_e6Vv
GET /v5/lending/info?coin=ETH HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1682045949295X-BAPI-RECV-WINDOW: 5000
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "OK",    "result": {        "list": [            {                "actualApy": "0.003688421873941958",                "coin": "ETH",                "loanToPoolRatio": "0.16855491872747133044",                "maxRedeemQty": "161",                "minPurchaseQty": "0.03",                "precision": "8",                "rate": "0.003411300771389848"            }        ]    },    "retExtInfo": {},    "time": 1682045942972}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例