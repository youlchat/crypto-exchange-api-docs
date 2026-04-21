[跳至主要内容](#)

本頁導覽

獲取Bybit服務器時間

信息

- 在極端市場波動期間, 此介面可能會出現延遲增加或資料傳遞暫時延遲的情況

### HTTP 請求 ​

GET /v5/market/time   Copy
### 請求參數 ​

無

### 響應參數 ​

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| timeSecond | string | Bybit服務器時間戳 (秒) |
| timeNano | string | Bybit 服務器時間戳 (微秒) |

[運行實例 >>](/docs/zh-TW/api-explorer/v5/market/time)
---

### 請求示例 ​

- HTTP
- Python
- Go
- Java
- Node.js

```codeBlockLines_e6Vv
GET /v5/market/time HTTP/1.1Host: api.bybit.com
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(testnet=True)print(session.get_server_time())
```

 

```codeBlockLines_e6Vv
import (    "context"    "fmt"    bybit "github.com/bybit-exchange/bybit.go.api")client := bybit.NewBybitHttpClient("", "", bybit.WithBaseURL(bybit.TESTNET))client.NewUtaBybitServiceNoParams().GetServerTime(context.Background())
```

 

```codeBlockLines_e6Vv
import com.bybit.api.client.service.BybitApiClientFactory;var client = BybitApiClientFactory.newInstance().newAsyncMarketDataRestClient();client.getServerTime(System.out::println);
```

 

```codeBlockLines_e6Vv
const { RestClientV5 } = require('bybit-api');const client = new RestClientV5({  testnet: true,});client  .getServerTime()  .then((response) => {    console.log(response);  })  .catch((error) => {    console.error(error);  });
```

 

### 響應示例 ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "OK",    "result": {        "timeSecond": "1688639403",        "timeNano": "1688639403423213947"    },    "retExtInfo": {},    "time": 1688639403423}
```

 

- HTTP 請求
- 請求參數
- 響應參數
- 請求示例
- 響應示例