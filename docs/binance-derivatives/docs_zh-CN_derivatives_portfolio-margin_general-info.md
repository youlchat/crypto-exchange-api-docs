[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 基本信息

## Rest 基本信息 ​

- 本篇列出REST接口的baseurl https://papi.binance.com
- 所有接口的响应都是JSON格式
- 响应中如有数组，数组元素以时间升序排列，越早的数据越提前。
- 所有时间、时间戳均为UNIX时间，单位为毫秒
- 所有数据类型采用JAVA的数据类型定义

### HTTP 返回代码 ​

- HTTP 4XX 错误码用于指示错误的请求内容、行为、格式。
- HTTP 403 错误码表示违反WAF限制(Web应用程序防火墙)。
- HTTP 429 错误码表示警告访问频次超限，即将被封IP
- HTTP 418 表示收到429后继续访问，于是被封了。
- HTTP 5XX 错误码用于指示Binance服务侧的问题。 如果返回内容里包含了报错信息 "Request occur unknown error." ，请稍后重试请求。
- HTTP 503 表示三种可能： 如果返回内容里包含了报错信息 "Unknown error, please check your request or try again later." ，则表示API服务端已经向业务核心提交了请求但未能获取响应，特别需要注意的是其不代表请求失败，而是未知。很可能已经得到了执行，也有可能执行失败，需要做进一步确认。 如果返回内容里包含了报错信息 "Service Unavailable." ，则表示本次API请求失败。这种情况下可能是服务暂不可用，您需要稍后重试。 如果返回内容里包含了报错信息 "Internal error; unable to process your request. Please try again." ，则表示本次API请求失败。这种情况下您如果需要的话可以选择立即重试。 如果返回内容里包含了报错信息 "Request throttled by system-level protection. Reduce-only/close-position orders are exempt. Please try again."(-1008)" 。这表示节点已超出最大并发限制，正在临时限流。平仓、仅减仓与取消订单均予以豁免，不会触发该错误。

### HTTP 503 状态码：错误类型与处理 ​

#### A. “Unknown error, please check your request or try again later.”（执行状态未知） ​

- 语义 ：API 成功接收请求，但在超时前未返回结果； 执行状态未知（可能已成功） 。
- 处理 ： 不要直接当失败重试 ；先通过 WebSocket 回报 或 orderId 查询 确认是否已执行，避免重复下单。 高峰期尽量使用 单笔下单 替代批量下单以降低不确定性。
- 是否计入限速 ： 可能计入，也可能不计入 , 请参考header中的rate计数信息

---

#### B. “Service Unavailable.”（失败） ​

- 语义 ：服务暂不可用； 100% 失败 。
- 处理 ： 退避重试 （如 200ms → 400ms → 800ms，上限 3–5 次）。
- 是否计入限速 ： 不计入

---

#### C. "Request throttled by system-level protection. Reduce-only/close-position orders are exempt. Please try again."（ -1008 ，失败） ​

- 语义 ：系统过载； 100% 失败 。
- 处理 ： 退避重试 并 降低并发 ；
- 适用接口 ： POST /fapi/v1/order / POST /dapi/v1/order / POST /papi/v1/order POST /fapi/v1/batchOrders / POST /dapi/v1/batchOrders / POST papi/v1/batchOrders
- 仅适用于 C 的豁免说明 ：当请求满足 只减仓/平仓 条件时（ closePosition = true ，或 positionSide = BOTH 且 reduceOnly = true ，或 LONG+SELL ，或 SHORT+BUY ）， 不会受 -1008 过载的影响或享有优先处理 ，以保障风险收敛。 覆盖接口： POST /fapi/v1/order 、 POST /dapi/v1/order 、 POST /papi/v1/order 、 POST /fapi/v1/batchOrders 、 POST /dapi/v1/batchOrders 、 POST /papi/v1/batchOrders （当参数满足只减仓/平仓判定）

### 接口错误代码 ​

- 每个接口都有可能抛出异常

> 异常响应格式如下：

```codeBlockLines_aHhF
{  "code": -1121,  "msg": "Invalid symbol."}
```

 

- 具体的错误码及其解释在错误代码

### 接口的基本信息 ​

- GET 方法的接口, 参数必须在 query string 中发送.
- POST , PUT , 和 DELETE 方法的接口, 参数可以在 query string 中发送，也可以在 request body 中发送(content type application/x-www-form-urlencoded )。允许混合这两种方式发送参数。但如果同一个参数名在query string和request body中都有，query string中的会被优先采用。
- 对参数的顺序不做要求。

## 访问限制 ​

- 违反上述任何一个访问限制都会收到HTTP 429，这是一个警告.

### IP 访问限制 ​

- 每个请求将包含一个 X-MBX-USED-权重-(intervalNum)(intervalLetter) 的头，其中包含当前IP所有请求的已使用权重。
- 每个路由都有一个"权重"，该权重确定每个接口计数的请求数。较重的接口和对多个交易对进行操作的接口将具有较重的"权重"。
- 收到429时，您有责任作为API退回而不向其发送更多的请求。
- 如果屡次违反速率限制和/或在收到429后未能退回，将导致API的IP被禁(http状态418)。
- 频繁违反限制，封禁时间会逐渐延长 ， 对于重复违反者，将会被封从2分钟到3天 。
- 访问限制是基于IP的，而不是API Key
- 统一账户IP访问频率限制为6000/min。

### 下单频率限制 ​

- 每个下单请求回报将包含一个 X-MBX-ORDER-COUNT-(intervalNum)(intervalLetter) 的头，其中包含当前账户已用的下单限制数量。
- 被拒绝或不成功的下单并不保证回报中包含以上头内容。
- 下单频率限制是基于每个账户计数的。
- 统一账户下单频率限制为1200/min。

## 接口鉴权类型 ​

- 每个接口都有自己的鉴权类型，鉴权类型决定了访问时应当进行何种鉴权
- 如果需要 API-key，应当在HTTP头中以 X-MBX-APIKEY 字段传递
- API-key 与 API-secret 是大小写敏感的
- 可以在网页用户中心修改API-key 所具有的权限，例如读取账户信息、发送交易指令、发送提现指令

| 鉴权类型 | 描述 |
| --- | --- |
| NONE | 不需要鉴权的接口 |
| TRADE | 需要有效的API-KEY和签名 |
| USER_DATA | 需要有效的API-KEY和签名 |
| USER_STREAM | 需要有效的API-KEY |
| MARKET_DATA | 需要有效的API-KEY |

## 需要签名的接口 (TRADE 与 USER_DATA) ​

- 调用这些接口时，除了接口本身所需的参数外，还需要传递 signature 即签名参数。
- 签名使用 HMAC SHA256 算法. API-KEY所对应的API-Secret作为 HMAC SHA256 的密钥，其他所有参数作为 HMAC SHA256 的操作对象，得到的输出即为签名。
- 签名大小写不敏感。
- 当同时使用query string和request body时， HMAC SHA256 的输入query string在前，request body在后

### 时间同步安全 ​

- 签名接口均需要传递 timestamp 参数, 其值应当是请求发送时刻的unix时间戳(毫秒)
- 服务器收到请求时会判断请求中的时间戳，如果是5000毫秒之前发出的，则请求会被认为无效。这个时间窗口值可以通过发送可选参数 recvWindow 来自定义。
- 另外，如果服务器计算得出客户端时间戳在服务器时间的‘未来’一秒以上，也会拒绝请求。

> 逻辑伪代码：

```codeBlockLines_aHhF
if (timestamp < (serverTime + 1000) && (serverTime - timestamp) <= recvWindow) {  // process request} else {  // reject request}
```

 

关于交易时效性 互联网状况并不100%可靠，不可完全依赖,因此你的程序本地到币安服务器的时延会有抖动.
这是我们设置 recvWindow 的目的所在，如果你从事高频交易，对交易时效性有较高的要求，可以灵活设置recvWindow以达到你的要求。

### POST /papi/v1/um/order 的示例 - HMAC Keys ​

以下是在linux bash环境下使用 echo openssl 和curl工具实现的一个调用接口下单的示例
apikey、secret仅供示范

| Key | Value |
| --- | --- |
| apiKey | dbefbc809e3e83c283a984c3a1459732ea7db1360ca80c5c2c8867408d28cc83 |
| secretKey | 2b5eb11e18796d12d88f13dc27dbbd02c2cc51ff7059765ed9821957d82bb4d9 |

| 参数 | 取值 |
| --- | --- |
| symbol | BTCUSDT |
| side | BUY |
| type | LIMIT |
| timeInForce | GTC |
| quantity | 1 |
| price | 9000 |
| recvWindow | 5000 |
| timestamp | 1591702613943 |

### 示例 1: 所有参数通过 query string 发送 ​

> 示例1:

> HMAC SHA256 签名:

```codeBlockLines_aHhF
$ echo -n "symbol=BTCUSDT&side=BUY&type=LIMIT&timeInForce=GTC&quantity=1&price=2000&recvWindow=5000×tamp=1611825601400" | openssl dgst -sha256 -hmac "YtP1BudNOWZE1ag5uzCkh4hIC7qSmQOu797r5EJBFGhxBYivjj8HIX0iiiPof5yG"    (stdin)= 3c661234138461fcc7a7d8746c6558c9842d4e10870d2ecbedf7777cad694af9
```

 

> curl 调用:

```codeBlockLines_aHhF
(HMAC SHA256)    $ curl -H "X-MBX-APIKEY: 22BjeOROKiXJ3NxbR3zjh3uoGcaflPu3VMyBXAg8Jj2J1xVSnY0eB4dzacdE9IWn" -X POST 'https://papi.binance.com/papi/v1/order' -d 'symbol=BTCUSDT&side=BUY&type=LIMIT&timeInForce=GTC&quantity=1&price=2000&recvWindow=5000×tamp=1611825601400&signature=7c12045972f6140e765e0f2b67d28099718df805732676494238f50be830a7d7'
```

 

- queryString: symbol=BTCUSDT  &side=BUY  &type=LIMIT  &timeInForce=GTC  &quantity=1  &price=0.1  &recvWindow=5000  &timestamp=1499827319559

### 示例 2: 所有参数通过 request body 发送 ​

> 示例2:

> HMAC SHA256 签名:

```codeBlockLines_aHhF
$ echo -n "symbol=BTCUSDT&side=BUY&type=LIMIT&timeInForce=GTC&quantity=1&price=2000&recvWindow=5000×tamp=1611825601400" | openssl dgst -sha256 -hmac "YtP1BudNOWZE1ag5uzCkh4hIC7qSmQOu797r5EJBFGhxBYivjj8HIX0iiiPof5yG"    (stdin)= 7c12045972f6140e765e0f2b67d28099718df805732676494238f50be830a7d7
```

 

> curl 调用:

```codeBlockLines_aHhF
(HMAC SHA256)   $ curl -H "X-MBX-APIKEY: 22BjeOROKiXJ3NxbR3zjh3uoGcaflPu3VMyBXAg8Jj2J1xVSnY0eB4dzacdE9IWn" -X POST 'https://papi.binance.com/papi/v1/order?symbol=BTCUSDT&side=BUY&type=LIMIT&timeInForce=GTC&quantity=1&price=2000&recvWindow=5000×tamp=1611825601400&signature=7c12045972f6140e765e0f2b67d28099718df805732676494238f50be830a7d7'
```

 

- requestBody: symbol=BTCUSDT  &side=BUY  &type=LIMIT  &timeInForce=GTC  &quantity=1  &price=9000  &recvWindow=5000  &timestamp=1591702613943

### 示例 3: 混合使用 query string 与 request body ​

> 示例3:

> HMAC SHA256 签名:

```codeBlockLines_aHhF
$ echo -n "symbol=BTCUSDT&side=BUY&type=LIMIT&timeInForce=GTCquantity=0.01&price=2000&recvWindow=5000×tamp=1611825601400" | openssl dgst -sha256 -hmac "YtP1BudNOWZE1ag5uzCkh4hIC7qSmQOu797r5EJBFGhxBYivjj8HIX0iiiPof5yG"    (stdin)= fa6045c54fb02912b766442be1f66fab619217e551a4fb4f8a1ee000df914d8e 
```

 

> curl 调用:

```codeBlockLines_aHhF
(HMAC SHA256)    $ curl -H "X-MBX-APIKEY: 22BjeOROKiXJ3NxbR3zjh3uoGcaflPu3VMyBXAg8Jj2J1xVSnY0eB4dzacdE9IWn" -X POST 'https://papi.binance.com/papi/v1/order?symbol=BTCUSDT&side=BUY&type=LIMIT&timeInForce=GTC' -d 'quantity=0.01&price=2000&recvWindow=5000×tamp=1611825601400&signature=fa6045c54fb02912b766442be1f66fab619217e551a4fb4f8a1ee000df914d8e'
```

 

- queryString:

symbol=BTCUSDT&side=BUY&type=LIMIT&timeInForce=GTC

- requestBody:

quantity=1&price=9000&recvWindow=5000&timestamp= 1591702613943

请注意，示例3中的签名有些许不同，在"GTC"和"quantity=1"之间 没有 "&"字符。

### POST /papi/v1/um/order 的示例 - RSA Keys ​

- 这将逐步介绍如何通过有效的签名发送 payload。
- 我们接受 PKCS#8 格式的 RSA Key。
- 要获取 API Key，您需要在您的账户上上传您的 RSA Public Key。

对于这个例子，Private Key 将被引用为 test-prv-key.pem 。

| Key | Value |
| --- | --- |
| apiKey | vE3BDAL1gP1UaexugRLtteaAHg3UO8Nza20uexEuW1Kh3tVwQfFHdAiyjjY428o2 |

| 参数 | 取值 |
| --- | --- |
| symbol | BTCUSDT |
| side | SELL |
| type | MARKET |
| quantity | 1.23 |
| recvWindow | 9999999 |
| timestamp | 1671090801999 |

> 有列出参数的签名 payload：

```codeBlockLines_aHhF
timestamp=1671090801999&recvWindow=9999999&symbol=BTCUSDT&side=SELL&type=MARKET&quantity=1.23
```

 

第1步: Payload

将参数列表排列成一个 string。 用 & 分隔每个参数。对于上述参数，签名 payload 如右所示。

第2步: 计算签名

2.1 - 将签名有效负载编码为 ASCII 数据。

> 第2.2步

```codeBlockLines_aHhF
$ echo -n 'timestamp=1671090801999&recvWindow=9999999&symbol=BTCUSDT&side=SELL&type=MARKET&quantity=1.23' | openssl dgst -keyform PEM -sha256 -sign ./test-prv-key.pem
```

 

2.2 - 使用带有 SHA-256 hash 函数的 RSASSA-PKCS1-v1_5 算法对 payload 进行签名。

> 第2.3步

```codeBlockLines_aHhF
$ echo -n 'timestamp=1671090801999&recvWindow=9999999&symbol=BTCUSDT&side=SELL&type=MARKET&quantity=1.23' | openssl dgst -keyform PEM -sha256 -sign ./test-prv-key.pem | openssl enc -base64aap36wD5loVXizxvvPI3wz9Cjqwmb3KVbxoym0XeWG1jZq8umqrnSk8H8dkLQeySjgVY91Ufs%2BBGCW%2B4sZjQEpgAfjM76riNxjlD3coGGEsPsT2lG39R%2F1q72zpDs8pYcQ4A692NgHO1zXcgScTGgdkjp%2Brp2bcddKjyz5XBrBM%3D
```

 

2.3 - 将输出编码为 base64 string。

> 第2.4步

```codeBlockLines_aHhF
$  echo -n 'timestamp=1671090801999&recvWindow=9999999&symbol=BTCUSDT&side=SELL&type=MARKET&quantity=1.23' | openssl dgst -keyform PEM -sha256 -sign ./test-prv-key.pem | openssl enc -base64 | tr -d '\n'aap36wD5loVXizxvvPI3wz9Cjqwmb3KVbxoym0XeWG1jZq8umqrnSk8H8dkLQeySjgVY91Ufs%2BBGCW%2B4sZjQEpgAfjM76riNxjlD3coGGEsPsT2lG39R%2F1q72zpDs8pYcQ4A692NgHO1zXcgScTGgdkjp%2Brp2bcddKjyz5XBrBM%3D
```

 

2.4 - 删除签名中的所有 \n 。

> 第2.5步

```codeBlockLines_aHhF
aap36wD5loVXizxvvPI3wz9Cjqwmb3KVbxoym0XeWG1jZq8umqrnSk8H8dkLQeySjgVY91Ufs%2BBGCW%2B4sZjQEpgAfjM76riNxjlD3coGGEsPsT2lG39R%2F1q72zpDs8pYcQ4A692NgHO1zXcgScTGgdkjp%2Brp2bcddKjyz5XBrBM%3D
```

 

2.5 - 由于签名可能包含 / 和 = ，这可能会导致发送请求时出现问题。 所以签名必须是 URL 编码的。

> 第2.6步

```codeBlockLines_aHhF
curl -H "X-MBX-APIKEY: vE3BDAL1gP1UaexugRLtteaAHg3UO8Nza20uexEuW1Kh3tVwQfFHdAiyjjY428o2" -X POST 'https://papi.binance.com/papi/v1/um/order?timestamp=1671090801999&recvWindow=9999999&symbol=BTCUSDT&side=SELL&type=MARKET&quantity=1.23&signature=aap36wD5loVXizxvvPI3wz9Cjqwmb3KVbxoym0XeWG1jZq8umqrnSk8H8dkLQeySjgVY91Ufs%2BBGCW%2B4sZjQEpgAfjM76riNxjlD3coGGEsPsT2lG39R%2F1q72zpDs8pYcQ4A692NgHO1zXcgScTGgdkjp%2Brp2bcddKjyz5XBrBM%3D'
```

 

2.6 - curl 命令

> Bash 脚本

```codeBlockLines_aHhF
#!/usr/bin/env bash# 设置身份验证：apiKey="vE3BDAL1gP1UaexugRLtteaAHg3UO8Nza20uexEuW1Kh3tVwQfFHdAiyjjY428o2"   ### 替换成您的 API Key# 设置您的请求:apiMethod="POST"apiCall="v1/order"apiParams="timestamp=1671090801999&recvWindow=9999999&symbol=BTCUSDT&side=SELL&type=MARKET&quantity=1.23"function rawurlencode {    local value="$1"    local len=${#value}    local encoded=""    local pos c o    for (( pos=0 ; pos<len ; pos++ ))    do        c=${value:$pos:1}        case "$c" in            [-_.~a-zA-Z0-9] ) o="${c}" ;;            * )   printf -v o '%%%02x' "'$c"        esac        encoded+="$o"    done    echo "$encoded"}ts=$(date +%s000)paramsWithTs="$apiParams×tamp=$ts"rawSignature=$(echo -n "$paramsWithTs" \               | openssl dgst -keyform PEM -sha256 -sign ./test-prv-key.pem \  ### 替换成您的 Private Key。不要与任何人共享此文件。               | openssl enc -base64 \               | tr -d '\n')signature=$(rawurlencode "$rawSignature")curl -H "X-MBX-APIKEY: $apiKey" -X $apiMethod \    "https://fapi.binance.com/fapi/$apiCall?$paramsWithTs&signature=$signature"
```

 

右边有示例 Bash 脚本执行上述类似的步骤.

- Rest 基本信息 HTTP 返回代码 HTTP 503 状态码：错误类型与处理 接口错误代码 接口的基本信息
- 访问限制 IP 访问限制 下单频率限制
- 接口鉴权类型
- 需要签名的接口 (TRADE 与 USER_DATA) 时间同步安全 POST /papi/v1/um/order 的示例 - HMAC Keys 示例 1: 所有参数通过 query string 发送 示例 2: 所有参数通过 request body 发送 示例 3: 混合使用 query string 与 request body POST /papi/v1/um/order 的示例 - RSA Keys