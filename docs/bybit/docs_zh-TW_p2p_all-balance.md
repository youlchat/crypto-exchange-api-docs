[跳至主要内容](#)

本頁導覽

You could get coin balance of all account types under the master account, and sub account.

### HTTP Request ​

GET /v5/asset/transfer/query-account-coins-balance

### Request Parameters ​

| Parameter | Required | Type | Comments |
| --- | --- | --- | --- |
| memberId | false | string | User Id. It is required when you use master api key to check sub account coin balance |
| accountType | true | string | Account type |
| coin | false | string | Coin name, uppercase only Query all coins if not passed Can query multiple coins, separated by comma. USDT,USDC,ETH Note: this field is mandatory for accountType= UNIFIED , and supports up to 10 coins each request |
| withBonus | false | integer | 0 (default): not query bonus. 1 : query bonus |

### Response Parameters ​

| Parameter | Type | Comments |
| --- | --- | --- |
| accountType | string | Account type |
| memberId | string | UserID |
| balance | array | Object |
| > coin | string | Currency |
| > walletBalance | string | Wallet balance |
| > transferBalance | string | Transferable balance |
| > bonus | string | Bonus |

### Request Example ​

- HTTP
- Python

```codeBlockLines_e6Vv
GET /v5/asset/transfer/query-account-coins-balance?accountType=FUND&coin=USDC HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1675866354698X-BAPI-RECV-WINDOW: 5000
```

 

```codeBlockLines_e6Vv
from bybit_p2p import P2Papi = P2P(    testnet=True,    api_key="xxxxxxxxxxxxxxxxxx",    api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx")print(api.get_current_balance(accountType="FUND", coin="USDC"))
```

 

### Response Example ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "success",    "result": {        "memberId": "XXXX",        "accountType": "FUND",        "balance": [            {                "coin": "USDC",                "transferBalance": "0",                "walletBalance": "0",                "bonus": ""            }        ]    },    "retExtInfo": {},    "time": 1675866354913}
```

 

- HTTP Request
- Request Parameters
- Response Parameters
- Request Example
- Response Example