[跳至主要内容](#)

本頁導覽

信息

無需再配置可劃轉的子帳號, 該限制已移除, 默認任意子帳號之間可以劃轉

該接口用於配置開啟萬能劃轉的子帳號列表。沒有進行配置的子帳號是無法進行萬能劃轉的。

提示

萬能劃轉是允許您將資金直接從一個子帳號劃轉到另一個子帳號，同樣允許母子帳號間的劃轉。

警告

僅支持母帳號API key

### HTTP 請求 ​

POST /v5/asset/transfer/save-transfer-sub-member   Copy
### 請求參數 ​

| 參數 | 是否必需 | 類型 | 說明 |
| --- | --- | --- | --- |
| subMemberIds | true | array < string > | 子帳號. 支持輸入多個子帳號，用逗號隔開, 比如, "uid1,uid2,uid3" |

### 響應參數 ​

無

### 請求示例 ​

- HTTP
- Python

```codeBlockLines_e6Vv
POST /v5/asset/transfer/save-transfer-sub-member HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1672147595971X-BAPI-RECV-WINDOW: 5000Content-Type: application/json{    "subMemberIds": ["554117,592324,592334"]}
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(    testnet=True,    api_key="xxxxxxxxxxxxxxxxxx",    api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",)print(session.enable_universal_transfer_for_sub_uid(    subMemberIds=["554117,592324,592334"],))
```

 

### Response Example ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "success",    "result": {},    "retExtInfo": {},    "time": 1672147593188}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- Response Example