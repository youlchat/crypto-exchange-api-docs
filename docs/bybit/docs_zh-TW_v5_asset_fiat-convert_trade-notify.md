[跳至主要内容](#)

本頁導覽

## 交易通知 ​

### Webhook URL ​

- Webhook_url ：在 trade-execute API 中提供

### Webhook Method ​

- HTTP Method ： POST

### Authentication ​

- 雙方共享 IP 白名單

### Headers ​

```codeBlockLines_e6Vv
Content-Type: application/jsontimestamp: xxxpublicKey: xxx
```

 

---

### Request Body ​

請求體為 JSON 格式，包含以下欄位：

| 欄位名稱 | 型別 | 說明 |
| --- | --- | --- |
| tradeNo | string | 交易訂單號 |
| status | string | 交易狀態： processing 、 success 或 failed |
| quoteTxId | string | 報價交易 ID，由系統產生，用於確認報價 |
| exchangeRate | string | 匯率 |
| fromCoin | string | 兌出幣種（賣出的幣） |
| fromCoinType | string | fromCoin 的幣種類型， fiat 或 crypto |
| toCoin | string | 兌入幣種（買入的幣） |
| toCoinType | string | toCoin 的幣種類型， fiat 或 crypto |
| fromAmount | string | 兌出幣種數量（賣出數量） |
| toAmount | string | 兌入幣種數量（依照匯率計算的買入數量） |
| createdAt | string | 交易建立時間 |

```codeBlockLines_e6Vv

```

 

- 交易通知 Webhook URL Webhook Method Authentication Headers Request Body