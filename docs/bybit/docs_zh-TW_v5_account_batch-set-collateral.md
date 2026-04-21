[跳至主要内容](#)

本頁導覽

用戶可以批量開啟或關閉統一帳戶中幣種抵押屬性，默認都是 關閉 的

### HTTP 請求 ​

POST /v5/account/set-collateral-switch-batch   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| request | true | array | Object |
| > coin | true | string | 幣種名稱 您可以從 這裡 獲取抵押品幣種 USDT, USDC不支持設置 |
| > collateralSwitch | true | string | ON : 開啟抵押, OFF : 關閉抵押 |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| result | Object |  |
| > list | array | Object |
| >> coin | string | 幣種名稱 |
| >> collateralSwitch | string | ON : 開啟抵押, OFF : 關閉抵押 |

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
POST /v5/account/set-collateral-switch-batch HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1704782042755X-BAPI-RECV-WINDOW: 5000Content-Type: application/jsonContent-Length: 371{    "request": [        {            "coin": "MATIC",            "collateralSwitch": "OFF"        },        {            "coin": "BTC",            "collateralSwitch": "OFF"        },        {            "coin": "ETH",            "collateralSwitch": "OFF"        },        {            "coin": "SOL",            "collateralSwitch": "OFF"        }    ]}
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(    testnet=True,    api_key="xxxxxxxxxxxxxxxxxx",    api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",)print(session.batch_set_collateral_coin(  request=[    {      "coin": "BTC",      "collateralSwitch": "ON",    },    {      "coin": "ETH",      "collateralSwitch": "ON",    }  ]))
```

 

```codeBlockLines_e6Vv
const { RestClientV5 } = require('bybit-api');const client = new RestClientV5({  testnet: true,  key: 'xxxxxxxxxxxxxxxxxx',  secret: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',});client  .batchSetCollateralCoin({    request: [      {        coin: 'BTC',        collateralSwitch: 'ON',      },      {        coin: 'ETH',        collateralSwitch: 'OFF',      },    ],  })  .then((response) => {    console.log(response);  })  .catch((error) => {    console.error(error);  });
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "SUCCESS",    "result": {        "list": [            {                "coin": "MATIC",                "collateralSwitch": "OFF"            },            {                "coin": "BTC",                "collateralSwitch": "OFF"            },            {                "coin": "ETH",                "collateralSwitch": "OFF"            },            {                "coin": "SOL",                "collateralSwitch": "OFF"            }        ]    },    "retExtInfo": {},    "time": 1704782042913}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例