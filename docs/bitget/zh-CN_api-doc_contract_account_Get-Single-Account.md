[跳到主要内容](#__docusaurus_skipToContent_fallback)

# 获取单个交易对账户信息

限速规则: 10次/1s (uid)

### 描述 ​

获取资产账户信息

### HTTP请求 ​

- GET /api/v2/mix/account/account

请求示例

```codeBlockLines_M058
curl "https://api.bitget.com/api/v2/mix/account/account?symbol=btcusdt&productType=USDT-FUTURES&marginCoin=usdt" \   -H "ACCESS-KEY:*******" \   -H "ACCESS-SIGN:*" \   -H "ACCESS-PASSPHRASE:*" \   -H "ACCESS-TIMESTAMP:1659076670000" \   -H "locale:en-US" \   -H "Content-Type: application/json" 
```

 

### 请求参数 ​

| 参数名 | 参数类型 | 是否必须 | 描述 |
| --- | --- | --- | --- |
| symbol | String | 是 | 交易对名称，例如"BTCUSDT" |
| productType | String | 是 | 产品类型  USDT-FUTURES U本位合约  COIN-FUTURES 币本位合约  USDC-FUTURES USDC合约 |
| marginCoin | String | 是 | 保证金币种，必须大写 |

返回示例

```codeBlockLines_M058
{  "code": "00000",  "msg": "success",  "requestTime": 1766991729861,  "data": {    "marginCoin": "USDT",    "locked": "0",    "available": "-4500.10469626",    "crossedMaxAvailable": "82755.86971252",    "isolatedMaxAvailable": "82755.86971252",    "maxTransferOut": "0",    "accountEquity": "-4767.74182959",    "usdtEquity": "-4767.7418295954693173",    "btcEquity": "-0.0530992998208352",    "crossedRiskRate": "0.002850528048353",    "crossedMarginLeverage": 14,    "isolatedLongLever": 14,    "isolatedShortLever": 14,    "marginMode": "crossed",    "posMode": "hedge_mode",    "unrealizedPL": "-267.6371333333333385",    "coupon": "0",    "crossedUnrealizedPL": "-19.4814333333333385",    "isolatedUnrealizedPL": "",    "grant": "0",    "assetMode": "union",    "isolatedMargin": null,    "crossedMargin": null  }}
```

 

### 返回参数 ​

| 返回字段 | 参数类型 | 字段说明 |
| --- | --- | --- |
| > marginCoin | String | 保证金币种 |
| > locked | String | 锁定数量(保证金币种)，有平仓单时会lock |
| > available | String | 账户可用数量 |
| > crossedMaxAvailable | String | 全仓最大可用来开仓余额(保证金币种) |
| > isolatedMaxAvailable | String | 逐仓最大可用来开仓余额(保证金币种) |
| > maxTransferOut | String | 最大可转出 |
| > accountEquity | String | 账户权益(保证金币种)，包含未实现盈亏（根据mark price计算） |
| > usdtEquity | String | 折算USDT账户权益 |
| > btcEquity | String | 折算BTC账户权益 |
| > crossedRiskRate | String | 全仓时风险率 |
| > crossedMarginLeverage | String | 全仓时杠杆倍数 |
| > isolatedLongLever | String | 逐仓时多头杠杆数 |
| > isolatedShortLever | String | 逐仓时空头杠杆数 |
| > marginMode | String | 保证金模式。  isolated逐仓模式；  crossed 全仓模式 |
| > posMode | String | 持仓模式  one_way_mode 单向持仓  hedge_mode 双向持仓 |
| > unrealizedPL | String | 未实现盈亏 |
| > coupon | String | 体验金 |
| > crossedUnrealizedPL | String | 全仓未实现盈亏 |
| > isolatedUnrealizedPL | String | 逐仓未实现盈亏 |
| > assetMode | String | 联合保证金  union 联合保证金  single 单币种保证金 |
| > grant | String | 合约空投券金额 |
| > isolatedMargin | String | 逐仓占用保证金 |
| > crossedMargin | String | 全仓占用保证金 |

### 您的阅读体验如何？

★

★

★

★

★

反馈建议