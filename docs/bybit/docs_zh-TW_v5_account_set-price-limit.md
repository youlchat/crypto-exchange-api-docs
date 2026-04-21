[跳至主要内容](#)

本頁導覽

您可以設定當限價單價格超過最高買價或最低賣價時，系統的行為方式。
您可以使用 查詢交易行為設置 接口查詢限價單行為

現貨

- 最高買入價格 : Min [Max(指數價格, 指數價格 × (1 + y%) + 2分鐘平均溢價), 指數價格 × (1 + z%)]
- 最低賣出價格 : Max [Min(指數價格, 指數價格 × (1 - y%) + 2分鐘平均溢價), 指數價格 × (1 - z%)]

合約

- 最高買入價格 : min( max( 指數價格 , 標記價格 × (1 + x%) ), 標記價格 × (1 + y%) )
- 最低賣出價格 : *max( min( 指數價格 , 標記價格 × (1 - x%) ), 標記價格 × (1 - y%) )

預設設定

- 現貨: modifyEnable = false. 若下單價格超出限制範圍，系統將拒絕該請求  對應 Get Limit Price Behaviour 接口返回值： lpaSpot = false , lpaPerp = true
- 合約: modifyEnable = true. 若下單價格超出限制範圍，系統會自動將價格調整至允許的最近邊界（即最高買價或最低賣價）。  對應 Get Limit Price Behaviour 接口返回值： lpaSpot = true , lpaPerp = false
- 設定 linear 或 inverse 會對整個 合約 生效

### HTTP 請求 ​

POST /v5/account/set-limit-px-action   Copy
### 請求參數 ​

| 參數 | 類型 | 說明 | 默認值 |
| --- | --- | --- | --- |
| category | true | string | linear , inverse , spot |
| modifyEnable | true | boolean | true : 允許系統自動修改價格  false : 拒絕請求 |

### 響應參數 ​

無

### 請求示例 ​

- HTTP
- Python
- Node.js

```codeBlockLines_e6Vv
POST /v5/account/set-limit-px-action HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXXX-BAPI-API-KEY: XXXXXXX-BAPI-TIMESTAMP: 1753255927950X-BAPI-RECV-WINDOW: 5000Content-Type: application/jsonContent-Length: 52{    "category": "spot",    "modifyEnable": true}
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(    testnet=True,    api_key="xxxxxxxxxxxxxxxxxx",    api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",)print(session.set_limit_price_action(    category="spot",    modifyEnable=True,))
```

 

```codeBlockLines_e6Vv

```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "success",    "result": {},    "retExtInfo": {},    "time": 1753255927952}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例