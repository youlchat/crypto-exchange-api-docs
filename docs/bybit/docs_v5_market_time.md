[Skip to main content](#)

On this page

info

- During periods of extreme market volatility, this interface may experience increased latency or temporary delays in data delivery

### HTTP Request ​

GET /v5/market/time   Copy
### Request Parameters ​

None

### Response Parameters ​

| Parameter | Type | Comments |
| --- | --- | --- |
| timeSecond | string | Bybit server timestamp (sec) |
| timeNano | string | Bybit server timestamp (nano) |

[RUN >>](/docs/api-explorer/v5/market/time)
---

### Request Example ​

- HTTP
- Python
- Java
- Go
- Node.js

```codeBlockLines_e6Vv
GET /v5/market/time HTTP/1.1Host: api.bybit.com
```

 

```codeBlockLines_e6Vv
from pybit.unified_trading import HTTPsession = HTTP(testnet=True)print(session.get_server_time())
```

 

```codeBlockLines_e6Vv
import com.bybit.api.client.service.BybitApiClientFactory;var client = BybitApiClientFactory.newInstance().newAsyncMarketDataRestClient();client.getServerTime(System.out::println);
```

 

```codeBlockLines_e6Vv
import (    "context"    "fmt"    bybit "github.com/bybit-exchange/bybit.go.api")client := bybit.NewBybitHttpClient("", "", bybit.WithBaseURL(bybit.TESTNET))client.NewUtaBybitServiceNoParams().GetServerTime(context.Background())
```

 

```codeBlockLines_e6Vv
const { RestClientV5 } = require('bybit-api');const client = new RestClientV5({  testnet: true,});client  .getServerTime()  .then((response) => {    console.log(response);  })  .catch((error) => {    console.error(error);  });
```

 

### Response Example ​

```codeBlockLines_e6Vv
{    "retCode": 0,    "retMsg": "OK",    "result": {        "timeSecond": "1688639403",        "timeNano": "1688639403423213947"    },    "retExtInfo": {},    "time": 1688639403423}
```

 

- HTTP Request
- Request Parameters
- Response Parameters
- Request Example
- Response Example