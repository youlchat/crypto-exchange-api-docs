[跳至主要内容](#)

本頁導覽

查詢 統一帳戶 下不同VIP等級的槓桿數據

信息

不需要鑒權

### HTTP 請求 ​

GET /v5/spot-margin-trade/data   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| vipLevel | false | string | VIP 等級 |
| currency | false | string | 幣種名稱 |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| vipCoinList | array | Object |
| > list | array | Object |
| >> borrowable | boolean | 幣種是否支持借貸 |
| >> collateralRatio | string | 由於新的階梯價值率邏輯, 該字段從2025年2月19日開始不再準確。請使用 查詢階梯價值率 |
| >> currency | string | 幣種名稱 |
| >> hourlyBorrowRate | string | 每小時借貸利率 |
| >> liquidationOrder | string | 強平順序 |
| >> marginCollateral | boolean | 幣種是否支持作為保證金 |
| >> maxBorrowingAmount | string | 最大借貸額度 |
| > vipLevel | string | VIP 等級 |

[運行實例 >>](/docs/zh-TW/api-explorer/v5/spot-margin-uta/vip-margin)
---

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
GET /v5/spot-margin-trade/data?vipLevel=No VIP¤cy=BTC HTTP/1.1Host: api-testnet.bybit.com
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(    testnet=True,    api_key="xxxxxxxxxxxxxxxxxx",    api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",)print(session.spot_margin_trade_get_vip_margin_data())
```

 

```codeBlockLines_e6Vv
const { RestClientV5 } = require('bybit-api');const client = new RestClientV5({  testnet: true,  key: 'xxxxxxxxxxxxxxxxxx',  secret: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',});client  .getVIPMarginData({    vipLevel: 'No VIP',    currency: 'BTC',  })  .then((response) => {    console.log(response);  })  .catch((error) => {    console.error(error);  });
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "success",    "result": {        "vipCoinList": [            {                "list": [                    {                        "borrowable": true,                        "collateralRatio": "0.95",                        "currency": "BTC",                        "hourlyBorrowRate": "0.0000015020640000",                        "liquidationOrder": "11",                        "marginCollateral": true,                        "maxBorrowingAmount": "3"                    }                ],                "vipLevel": "No VIP"            }        ]    }}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例