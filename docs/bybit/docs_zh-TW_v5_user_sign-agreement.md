[跳至主要内容](#)

本頁導覽

通過該接口, 您可以完成貴金融合約協議的簽署, 只有在完成簽署後, 才能進行交易貴金屬合約

信息

- 請使用母帳戶調用接口, 子帳戶不支持。一旦母帳戶簽署後，所有子帳戶都可以交易
- API key權限需要擁有其中之一"帳戶劃轉, 母子帳戶劃轉, 提幣"

### HTTP 請求 ​

POST /v5/user/agreement   Copy
### 請求參數 ​

| 參數 | 是否必須 | 類型 | 說明 |
| --- | --- | --- | --- |
| category | false | integer | 2 : 貴金屬(黃金、白銀)合約協議，股票永續合約共用此協議  3 : 原油合約協議  category 與 categoryV2 二選一必傳。該字段仍然可用，但後續新增的枚舉值將不再添加至此字段，請使用 categoryV2 。 |
| categoryV2 | false | integer | 1 : 貴金屬(黃金、白銀)合約協議，股票永續合約共用此協議  2 : 原油合約協議  category 與 categoryV2 二選一必傳。建議使用此字段，後續新增的枚舉值將統一添加至此字段。 |
| agree | true | boolean | true |

### 返回參數 ​

無

### 請求示例 ​

```codeBlockLines_e6Vv
POST /v5/user/agreement HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXXX-BAPI-API-KEY: XXXXXXX-BAPI-TIMESTAMP: 1772695036541X-BAPI-RECV-WINDOW: 5000Content-Type: application/jsonContent-Length: 40{    "agree": true,    "categoryV2": 2}
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "success",    "result": {},    "retExtInfo": {},    "time": 1772695037330}
```

 

- HTTP 請求
- 請求參數
- 返回參數
- 請求示例
- 響應示例