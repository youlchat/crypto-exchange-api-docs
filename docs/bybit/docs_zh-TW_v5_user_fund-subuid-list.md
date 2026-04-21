[跳至主要内容](#)

本頁導覽

託管機構可以通過這個接口查詢到基金託管子帳戶列表

提示

在調用接口時，使用的API key至少需要擁有以下其中一種權限

- 母API key: "Account Transfer（資產帳戶劃轉）", "Subaccount Transfer（母子帳戶劃轉）", "Withdrawal（提幣）"

### HTTP 請求 ​

GET /v5/user/escrow_sub_members   Copy
### 請求參數 ​

| 參數 | 是否必須 | 類型 | 說明 |
| --- | --- | --- | --- |
| pageSize | false | string | 數據頁大小. 每次至多返回100條 |
| nextCursor | false | string | 游標. 傳入響應中的 nextCursor 來獲取下一頁的數據 |

### 返回參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| subMembers | array | Object |
| > uid | string | 子帳戶userId |
| > username | string | 用戶名 |
| > memberType | integer | 12 : 基金託管子帳戶 |
| > status | integer | 帳戶狀態. 1 : 正常 2 : 登陸封禁 4 : 凍結 |
| > accountMode | integer | 帳戶模式. 1 : 經典帳戶 3 : UTA帳戶 |
| > remark | string | 備註 |
| nextCursor | string | 下一頁數據的游標. 返回"0"表示沒有更多的數據了 |

### 請求示例 ​

- HTTP
- Python

```codeBlockLines_e6Vv
GET /v5/user/escrow_sub_members?pageSize=2 HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1739763787703X-BAPI-RECV-WINDOW: 5000Content-Type: application/json
```

 

```codeBlockLines_e6Vv

```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "",    "result": {        "subMembers": [            {                "uid": "104274894",                "username": "Private_Wealth_Management",                "memberType": 12,                "status": 1,                "remark": "earn fund",                "accountMode": 3            },            {                "uid": "104274884",                "username": "Private_Wealth_Management",                "memberType": 12,                "status": 1,                "remark": "earn fund",                "accountMode": 3            }        ],        "nextCursor": "344"    },    "retExtInfo": {},    "time": 1739763788699}
```

 

- HTTP 請求
- 請求參數
- 返回參數
- 請求示例
- 響應示例