[跳至主要内容](#)

本頁導覽

批量查詢鏈上代幣的價格、24 小時漲跌幅、成交量、市值等行情數據。

信息

- 單次請求最多查詢 20 個代幣
- 代幣通過 chainCode + tokenAddress 組合識別 — 可從 獲取業務代幣列表 或 查詢資產列表 獲取
- 若需發現新代幣，請使用 獲取業務代幣列表

### HTTP 請求 ​

POST /v5/alpha/trade/biz-token-price-list   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| tokenAddressInfo | true | array | 代幣標識列表，單次最多 20 個 |
| > chainCode | true | string | 區塊鏈代碼，如 ETH 、 SOL 、 BSC |
| > tokenAddress | true | string | 指定鏈上的代幣合約地址 |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| tokenPriceInfoList | array | 代幣價格信息列表 |
| > chainCode | string | 區塊鏈代碼 |
| > tokenAddress | string | 代幣合約地址 |
| > price | string | 當前價格（USD） |
| > change24h | string | 24 小時漲跌幅（小數），如 0.15 = +15% |
| > vol24h | string | 24 小時交易量（USD） |
| > marketCap | string | 市值（USD） |
| > liquidity | string | 總流動性（USD） |
| > holders | string | 持幣地址數 |

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
POST /v5/alpha/trade/biz-token-price-list HTTP/1.1Host: api.bybit.comX-BAPI-SIGN: XXXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1704067200000X-BAPI-RECV-WINDOW: 5000Content-Type: application/json{    "tokenAddressInfo": [        {            "chainCode": "ETH",            "tokenAddress": "0x6982508145454ce325ddbe47a25d4ec3d2311933"        },        {            "chainCode": "SOL",            "tokenAddress": "DezXAZ8z7PnrnRJjz3wXBoRgixCa6xjnB7YaB1pPB263"        }    ]}
```

 

```codeBlockLines_e6Vv

```

 

```codeBlockLines_e6Vv

```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "OK",    "result": {        "tokenPriceInfoList": [            {                "chainCode": "ETH",                "tokenAddress": "0x6982508145454ce325ddbe47a25d4ec3d2311933",                "price": "0.00001",                "change24h": "0.15",                "vol24h": "125000000",                "marketCap": "4200000000",                "liquidity": "50000000",                "holders": "250000"            }        ]    },    "retExtInfo": {},    "time": 1704067200000}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例