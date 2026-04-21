[跳至主要内容](#)

本頁導覽

提示

這是公共接口，無需鑒權。

### HTTP 請求 ​

GET /v5/ins-loan/ensure-tokens   Copy
### 請求參數 ​

| 參數 | 是否必須 | 類型 | 說明 |
| --- | --- | --- | --- |
| productId | false | string | 產品ID. 若不傳，則返回所有產品的保證金幣種信息. 現貨返回折算率大於0的幣種. |

### 返回參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| marginToken | array | Object |
| > productId | string | 產品ID |
| > spotToken | array | 現貨保證金幣種信息 |
| >> token | string | 保證金幣種 |
| >> convertRatio | string | 保證金幣種折算率 |
| > contractToken | array | 合約保證金幣種信息 |
| >> token | string | 保證金幣種 |
| >> convertRatio | string | 保證金幣種折算率 |

### 請求示例 ​

```codeBlockLines_e6Vv
GET /v5/ins-loan/ensure-tokens?productId=70 HTTP/1.1Host: api-testnet.bybit.com
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "",    "result": {        "marginToken": [            {                "productId": "70",                "spotToken": [                    {                        "token": "BTC",                        "convertRatio": "1.00000000"                    },                    {                        "token": "ETH",                        "convertRatio": "1.00000000"                    },                    {                        "token": "USDT",                        "convertRatio": "1"                    }                ],                "contractToken": [                    {                        "token": "USDT",                        "convertRatio": "1"                    }                ]            }        ]    },    "retExtInfo": {},    "time": 1669363954802}
```

 

- HTTP 請求
- 請求參數
- 返回參數
- 請求示例
- 響應示例