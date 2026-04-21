[跳至主要内容](#)

本頁導覽

### 設定 API 速率限制 ​

> API 速率限制：每秒 50 個請求

信息

- 如果請求接口使用者是母帳戶，需要提頻的uid必須是所屬該母帳戶
- 如果請求使用者非母帳戶，則提頻的uid必須是自己
- UID必須屬於機構用户

### HTTP 請求 ​

POST /v5/apilimit/set   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| list | true | array | Object |
| > uids | true | string | uid列表，多個以逗號隔開 |
| > bizType | true | string | 業務類型 |
| > rate | true | integer | api rate limit 每秒頻率 |

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| list | array | Object |
| > uids | string | uid列表，多個以逗號隔開 |
| > bizType | string | 業務類型 |
| > rate | integer | api rate limit 每秒頻率 |
| > success | boolean | 是否成功 |
| > msg | string | 結果訊息 |

### 請求實例 ​

```codeBlockLines_e6Vv
POST /v5/apilimit/set HTTP/1.1Host: api.bybit.comX-BAPI-SIGN: XXXXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1711420489915X-BAPI-RECV-WINDOW: 5000Content-Type: application/json{    "list": [        {            "uids": "106293838",            "bizType": "DERIVATIVES",            "rate": 50        }    ]}
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "success",    "result": {        "result": [            {                "uids": "290118",                "bizType": "SPOT",                "rate": 600,                "success": true,                "msg": "API limit updated successfully"            }        ]    },    "retExtInfo": {},    "time": 1754894296913}
```

 

- 設定 API 速率限制
- HTTP 請求
- 請求參數
- 響應參數
- 請求實例
- 響應示例