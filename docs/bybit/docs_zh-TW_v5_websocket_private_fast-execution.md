[跳至主要内容](#)

本頁導覽

精簡版本的個人成交推送, 相比原始的快速成交流, 延遲更加低

提示

- 支持USDT永續, USDC永續, USDC交割, 反向永續, 反向交割, 現貨和期權的成交推送
- 僅推送 execType =Trade的消息

All-In-One Topic: execution.fast  Categorised Topic: execution.fast.linear , execution.fast.inverse , execution.fast.spot , execution.fast.option

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| topic | string | Topic名 |
| creationTime | number | 消息數據創建時間 |
| data | array | Object |
| > category | string | 產品類型 linear , inverse , spot , option |
| > symbol | string | 合約名稱 |
| > orderId | string | 訂單ID |
| > isMaker | boolean | true : maker成交, false : taker成交 |
| > orderLinkId | string | 用戶自定義訂單ID maker成交總是返回 "" 當maker訂單在訂單簿中轉化成了taker單(比如修改了價格), 這種情況orderLinkId也是 "" 期權: maker成交永遠返回 "" , taker成交永遠返回orderLinkId |
| > side | string | 訂單方向.買： Buy ,賣： Sell |
| > execId | string | 成交Id |
| > execPrice | string | 成交價格 |
| > execQty | string | 成交數量 |
| > execTime | string | 成交時間（毫秒） |
| > seq | long | 序列號, 用於關聯成交和倉位的更新 同一時間有多筆成交, seq相同 不同的幣對會存在相同seq, 可以使用seq + symbol來做唯一性識別 |

### 訂閱示例 ​

```codeBlockLines_e6Vv
{    "op": "subscribe",    "args": [        "execution.fast"    ]}
```

 

```codeBlockLines_e6Vv

```

 

### 推送示例 ​

```codeBlockLines_e6Vv
{    "topic": "execution.fast",    "creationTime": 1716800399338,    "data": [        {            "category": "linear",            "symbol": "ICPUSDT",            "execId": "3510f361-0add-5c7b-a2e7-9679810944fc",            "execPrice": "12.015",            "execQty": "3000",            "orderId": "443d63fa-b4c3-4297-b7b1-23bca88b04dc",            "isMaker": false,            "orderLinkId": "test-00001",            "side": "Sell",            "execTime": "1716800399334",            "seq": 34771365464        }    ]}
```

 

- 響應參數
- 訂閱示例
- 推送示例