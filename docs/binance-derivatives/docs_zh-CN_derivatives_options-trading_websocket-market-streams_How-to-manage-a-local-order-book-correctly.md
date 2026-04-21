[跳到主要内容](#__docusaurus_skipToContent_fallback)

# 如何正确在本地维护一个orderbook副本

1. - 订阅 wss://fstream.binance.com/public/stream?streams=btc-200630-9000-p@depth@100ms
2. - 开始缓存收到的更新。同一个价位，后收到的更新覆盖前面的。
3. - 访问Rest接口 ** https://eapi.binance.com/eapi/v1/depth?symbol=btc-200630-9000-p&limit=1000**获得一个1000档的深度快照
4. - 将目前缓存到的信息中 u < 步骤3中获取到的快照中的 lastUpdateId 的部分丢弃(丢弃更早的信息，已经过期)。
5. - 将深度快照中的内容更新到本地orderbook副本中，并从websocket接收到的第一个 U <= ``lastUpdateId 且 u > = ``lastUpdateId 的event开始继续更新本地副本。

- U = 来自 WebSocket 流的 firstUpdateId（第一个更新 ID）。
- u = 来自 WebSocket 流的 finalUpdateId（最后一个更新 ID）。
- lastUpdateId = 你从 REST 深度快照中获取的 更新 ID。

1. - 每一个新event的 pu 应该等于上一个event的 u ，否则可能出现了丢包，请从step3重新进行初始化。
2. - 每一个event中的挂单量代表这个价格目前的挂单量 绝对值 ，而不是相对变化。
3. - 如果某个价格对应的挂单量为0，表示该价位的挂单已经撤单或者被吃，应该移除这个价位。