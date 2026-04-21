[跳到主要内容](#__docusaurus_skipToContent_fallback)

# 连接

- Base Url： wss://fstream.binance.com/public/ or wss://fstream.binance.com/market/
- 订阅单一stream格式为 /ws/<streamName>
- 组合streams的URL格式为 /stream?streams=<streamName1>/<streamName2>/<streamName3>
- 连接样例： wss://fstream.binance.com/public/ws/btc-210630-9000-p@optionTicker wss://fstream.binance.com/market/stream?streams=btc-210630-9000-p@markPriceoptionMarkPrice
- 订阅组合streams时，事件payload会以这样的格式封装 {"stream":"<streamName>","data":<rawPayload>}
- 订阅stream的交易对需要 小写
- 每个链接有效期不超过24小时，请妥善处理断线重连。
- 服务端每5分钟会发送ping帧，客户端应当在15分钟内回复pong帧，否则服务端会主动断开链接。允许客户端发送不成对的pong帧(即客户端可以以高于15分钟每次的频率发送pong帧保持链接)。
- Websocket服务器每秒最多接受10个订阅消息。
- 如果用户发送的消息超过限制，连接会被断开连接。反复被断开连接的IP有可能被服务器屏蔽。
- 单个连接最多可以订阅 200 个Streams。