[跳到主要内容](#__docusaurus_skipToContent_fallback)

# 行情频道

### 描述 ​

获取产品的最新成交价、买一价、卖一价和24小时交易量等信息，有变化（成交、买一卖一发）时：300ms 至 400ms

请求示例

```codeBlockLines_M058
{    "op": "subscribe",    "args": [        {            "instType": "USDT-FUTURES",            "channel": "ticker",            "instId": "BTCUSDT"        }    ]}
```

 

### 请求参数 ​

| 参数名 | 参数类型 | 是否必须 | 描述 |
| --- | --- | --- | --- |
| op | String | 是 | 操作, subscribe unsubscribe |
| args | List < Object > | 是 | 请求订阅的频道列表 |
| > instType | String | 是 | 产品类型  USDT-FUTURES U本位合约  COIN-FUTURES 币本位合约  USDC-FUTURES USDC合约 |
| > channel | String | 是 | 频道名 |
| > instId | String | 是 | 产品ID  如：ETHUSDT |

订阅返回示例

```codeBlockLines_M058
{    "event": "subscribe",    "arg": {        "instType": "USDT-FUTURES",        "channel": "ticker",        "instId": "BTCUSDT"    }}
```

 

### 返回参数 ​

| 返回字段 | 参数类型 | 字段说明 |
| --- | --- | --- |
| event | String | 事件 |
| arg | Object | 订阅的频道 |
| > instType | String | 产品类型 |
| > channel | String | 频道名 |
| > instId | String | 产品ID  如：ETHUSDT |
| code | String | 错误码 |
| msg | String | 错误消息 |

推送返回示例

```codeBlockLines_M058
{  "data": [    {      "lastPr": "87673.6",      "symbol": "BTCUSDT",      "indexPrice": "87714.0732915359034044",      "open24h": "87027.0",      "nextFundingTime": "1766678400000",      "bidPr": "87673.6",      "change24h": "0.00743",      "quoteVolume": "1521198076.61216",      "deliveryPrice": "0",      "askSz": "14.333",      "low24h": "86542.5",      "symbolType": "1",      "openUtc": "87628.9",      "instId": "BTCUSDT",      "bidSz": "6.9129",      "markPrice": "87673.7",      "high24h": "88022.1",      "askPr": "87673.7",      "holdingAmount": "28135.5456",      "baseVolume": "17398.1612",      "fundingRate": "0.000055",      "ts": "1766674540816"    }  ],  "arg": {    "instType": "USDT-FUTURES",    "instId": "BTCUSDT",    "channel": "ticker"  },  "action": "snapshot",  "ts": 1766674540817}
```

 

### 推送数据参数 ​

| 返回字段 | 参数类型 | 字段说明 |
| --- | --- | --- |
| arg | Object | 订阅成功的频道 |
| > instType | String | 产品类型  USDT-FUTURES U本位合约  COIN-FUTURES 币本位合约  USDC-FUTURES USDC合约 |
| > channel | String | 频道名 |
| > instId | String | 产品ID |
| action | String | 推送数据动作，增量推送数据还是全量推送数据 |
| data | List | 订阅的数据 |
| > instId | String | 产品ID |
| > lastPr | String | 最新成交价 |
| > askPr | String | 卖一价 |
| > bidPr | String | 买一价 |
| > high24h | String | 24小时最高价 |
| > low24h | String | 24小时最低价 |
| > change24h | String | 24小时涨跌幅 |
| > fundingRate | String | 资金费率 |
| > nextFundingTime | String | 下次资金费率结算时间，  Unix时间戳的毫秒数格式，如 1597026383085 |
| > ts | String | 系统时间， 当前数据时间戳 Unix时间戳的毫秒数格式，如 1597026383085 |
| > markPrice | String | 标记价格 |
| > indexPrice | String | 指数价格 |
| > holdingAmount | String | 持仓量 |
| > baseVolume | String | 交易币交易量 |
| > quoteVolume | String | 计价币交易额 |
| > openUtc | String | UTC 00:00时刻价格 |
| > symbolType | String | SymbolType：1- > 永续 2- > 交割 |
| > symbol | String | 交易对 |
| > deliveryPrice | String | 交割合约交割价，symbolType=1（永续）时为0  交割合约前一小时推送该字段 |
| > bidSz | String | 买一量 |
| > askSz | String | 卖一量 |
| > open24h | String | 开盘价 24小时。 开盘时间为24小时相对比，即：现在为2号19点，那么开盘时间对应为1号19点。 |
| ts | String | 数据推送时间 |

### 您的阅读体验如何？

★

★

★

★

★

反馈建议