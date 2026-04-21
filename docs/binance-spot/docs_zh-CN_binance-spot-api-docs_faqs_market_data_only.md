[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 仅提供市场数据的URL

这些 URL 不需要任何身份验证（即不需要 API Key）并且仅提供公开市场数据。

### RESTful API ​

在 RESTful API 上，您可以在 data-api.binance.vision 上访问以下接口：

- GET /api/v3/aggTrades
- GET /api/v3/avgPrice
- GET /api/v3/depth
- GET /api/v3/exchangeInfo
- GET /api/v3/klines
- GET /api/v3/ping
- GET /api/v3/ticker
- GET /api/v3/ticker/24hr
- GET /api/v3/ticker/bookTicker
- GET /api/v3/ticker/price
- GET /api/v3/time
- GET /api/v3/trades
- GET /api/v3/uiKlines

请求示例:

```codeBlockLines_aHhF
curl -sX GET "https://data-api.binance.vision/api/v3/exchangeInfo?symbol=BTCUSDT" 
```

 

### Websocket Streams ​

也可以通过 Websocket 市场数据的 URL data-stream.binance.vision 提取公共市场数据。
此域名所提供的 stream 与 Websocket Market Streams_CN 文档中的相同。
请注意账户信息推送 无法 从此 URL 获得。

请求示例:

```codeBlockLines_aHhF
wss://data-stream.binance.vision:443/ws/btcusdt@kline_1m
```

 

- RESTful API
- Websocket Streams