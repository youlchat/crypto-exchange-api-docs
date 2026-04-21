[跳至主要内容](#)

本頁導覽

查詢統一帳戶借貸的階梯價值率

信息

不需要鑒權

### HTTP 請求 ​

GET /v5/spot-margin-trade/collateral   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| currency | false | string | 幣種名稱 |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| list | array | Object |
| > currency | string | 幣種名稱 |
| > collateralRatioList | array | Object |
| >> maxQty | string | 梯度區間上限, 單位是幣種, 如"BTC", "" 表示正無窮 |
| >> minQty | string | 梯度區間下限, 單位是幣種, 如"BTC", 最小值是0 |
| >> collateralRatio | string | 抵押率 |

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
GET /v5/spot-margin-trade/collateral?currency=BTC HTTP/1.1Host: api-testnet.bybit.com
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(    testnet=True,)print(session.get_tiered_collateral_ratio(    currency="BTC",))
```

 

```codeBlockLines_e6Vv

```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "OK",    "result": {        "list": [            {                "currency": "BTC",                "collateralRatioList": [                    {                        "minQty": "0",                        "maxQty": "1000000",                        "collateralRatio": "0.85"                    },                    {                        "minQty": "1000000",                        "maxQty": "",                        "collateralRatio": "0"                    }                ]            }        ]    },    "retExtInfo": "{}",    "time": 1739848984945}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例