[跳至主要内容](#)

本頁導覽

您可以查詢當限價單價格超過最高買價或最低賣價時，系統的行為方式。回傳結果同時包含 Delta 中性模式 的開啟狀態。

現貨

- 最高買入價格 : Min [Max(指數價格, 指數價格 × (1 + y%) + 2分鐘平均溢價), 指數價格 × (1 + z%)]
- 最低賣出價格 : Max [Min(指數價格, 指數價格 × (1 - y%) + 2分鐘平均溢價), 指數價格 × (1 - z%)]

合約

- 最高買入價格 : min( max( 指數價格 , 標記價格 × (1 + x%) ), 標記價格 × (1 + y%) )
- 最低賣出價格 : *max( min( 指數價格 , 標記價格 × (1 - x%) ), 標記價格 × (1 - y%) )

預設設定

- 現貨: lpaSpot = false. 若下單價格超出限制範圍，系統將拒絕該請求
- 合約: lpaPerp = false. 若下單價格超出限制範圍，系統會自動將價格調整至允許的最近邊界（即最高買價或最低賣價）。

### HTTP 請求 ​

GET /v5/account/user-setting-config   Copy
### 請求參數 ​

無

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| result | array | Object |
| > lpaSpot | boolean | true : 若下單價格超出限制範圍，系統會自動將價格調整至允許的最近邊界 false : 若下單價格超出限制範圍，系統將拒絕該請求 |
| > lpaPerp | boolean | true : 若下單價格超出限制範圍，系統將拒絕該請求 false : 若下單價格超出限制範圍，系統會自動將價格調整至允許的最近邊界 |
| > deltaEnable | boolean | Delta 中性模式 是否已開啟。 true : 已開啟； false : 已關閉 |
| > smsef | boolean | 現貨MNT手續費抵扣開關。 true : 已開啟； false : 已關閉 |
| > fmsef | boolean | 合約MNT手續費抵扣開關。 true : 已開啟； false : 已關閉 |

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
GET /v5/account/user-setting-config HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXXX-BAPI-API-KEY: XXXXXXX-BAPI-TIMESTAMP: 1753255927950X-BAPI-RECV-WINDOW: 5000Content-Type: application/jsonContent-Length: 52
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(    testnet=True,    api_key="xxxxxxxxxxxxxxxxxx",    api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",)print(session.get_user_setting_config())
```

 

```codeBlockLines_e6Vv

```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "OK",    "result": {        "lpaSpot": false,        "lpaPerp": false,        "smsef": false,        "fmsef": false    },    "retExtInfo": {},    "time": 1773234932707}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例