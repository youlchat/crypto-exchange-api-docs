[跳至主要内容](#)

本頁導覽

### HTTP Request ​

POST /v5/p2p/order/simplifyList

信息

Returns 90 days of orders by default. Orders are accessible up to 180 days in the past.

### Request Parameters ​

| Parameter | Required | Type | Comments |
| --- | --- | --- | --- |
| page | true | integer | Page number to query |
| size | true | integer | Rows to query per page, max is 30 |
| status | false | integer | Order status 5 : waiting for chain (only web3) 10 : waiting for buyer to pay 20 : waiting for seller to release 30 : appealing 40 : order cancelled 50 : order finished 60 : paying (only when paying online) 70 : pay fail (only when paying online) 80 : exception cancelled (the coin convert to other coin, only hotswap) 90 : waiting for buyer to select tokenId 100 : objectioning 110 : waiting for the user to raise an objection |
| beginTime | false | string | Begin time |
| endTime | false | string | End time |
| tokenId | false | string | Token id |
| side | false | integer | 0 : Buy, 1 : Sell |

### Response Parameters ​

| Parameter | Type | Comments |
| --- | --- | --- |
| count | integer | Total order number |
| items | Object |  |
| > id | string | Order ID |
| > side | integer | Order trade type. 0 : Buy, 1 : Sell |
| > tokenId | string | Token ID |
| > orderType | string | Order type ORIGIN : normal p2p order SMALL_COIN : HotSwap p2p order WEB3 : web3 p2p order |
| > amount | string | Seller/buyer trade amount |
| > currencyId | string | Currency ID |
| > price | string | Order price |
| > fee | string | Trading fee |
| > targetNickName | string | Counterparty nickname |
| > targetUserId | string | Counterparty UID |
| > status | integer | Order status |
| > createDate | string | Order create time |
| > transferLastSeconds | string | The buyer's remaining transfer time |
| > userId | string | The UID of the current query user |
| > sellerRealName | string | Seller's real name |
| > buyerRealName | string | Buyer's real name |
| > Extension | Object | Order extension information |
| >> isDelayWithdraw | boolean | If the withdrawal is delayed |
| >> delayTime | string | Delay time |
| >> startTime | string | Delay start time |

### Request Example ​

- HTTP
- Python

```codeBlockLines_e6Vv
POST /v5/p2p/order/simplifyList HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1741774253544X-BAPI-RECV-WINDOW: 5000Content-Type: application/json{    "status": null,    "beginTime": null,    "endTime": null,    "tokenId": null,    "side": null,    "page": 1,    "size": 1}
```

 

```codeBlockLines_e6Vv
from bybit_p2p import P2Papi = P2P(    testnet=True,    api_key="xxxxxxxxxxxxxxxxxx",    api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx")print(api.get_orders(    page=1,    size=1))
```

 

### Response Example ​

```codeBlockLines_e6Vv
{    "ret_code": 0,    "ret_msg": "SUCCESS",    "result": {        "count": 3,        "items": [            {                "id": "1899742990873296896",                "side": 1,                "tokenId": "USDT",                "orderType": "ORIGIN",                "amount": "64.400",                "currencyId": "EUR",                "price": "0.920",                "notifyTokenQuantity": "70.0000",                "notifyTokenId": "USDT",                "fee": "0",                "targetNickName": "test",                "targetUserId": "290118",                "status": 70,                "selfUnreadMsgCount": "0",                "createDate": "1741769000000",                "transferLastSeconds": "0",                "appealLastSeconds": "0",                "userId": "1448939",                "sellerRealName": "TEST",                "buyerRealName": "1111 ",                "judgeInfo": {                    "autoJudgeUnlockTime": "0",                    "dissentResult": "",                    "preDissent": "",                    "postDissent": ""                },                "unreadMsgCount": "0",                "extension": {                    "isDelayWithdraw": false,                    "delayTime": "0",                    "startTime": ""                },                "bulkOrderFlag": false            }        ]    },    "ext_code": "",    "ext_info": {},    "time_now": "1741774253.840364"}
```

 

- HTTP Request
- Request Parameters
- Response Parameters
- Request Example
- Response Example