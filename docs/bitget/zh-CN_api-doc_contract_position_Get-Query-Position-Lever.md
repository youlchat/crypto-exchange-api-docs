[跳到主要内容](#__docusaurus_skipToContent_fallback)

# 获取仓位档位梯度配置

限速规则: 10次/1s (IP)

### 描述 ​

获取某交易对的仓位档位梯度配置

### HTTP请求 ​

- GET /api/v2/mix/market/query-position-lever

请求示例

```codeBlockLines_M058
curl "https://api.bitget.com/api/v2/mix/market/query-position-lever?symbol=BTCUSDT&productType=usdt-futures"
```

 

### 请求参数 ​

| 参数名 | 参数类型 | 是否必须 | 描述 |
| --- | --- | --- | --- |
| productType | String | 是 | 产品类型  USDT-FUTURES U本位合约  COIN-FUTURES 币本位合约  USDC-FUTURES USDC合约 |
| symbol | String | 是 | 交易币对 |

返回示例

```codeBlockLines_M058
{    "code": "00000",    "msg": "success",    "requestTime": 1695867562585,    "data": [        {            "symbol": "BTCUSDT",            "level": "1",            "startUnit": "0",            "endUnit": "50000",            "leverage": "125",            "keepMarginRate": "0.004"        },        {            "symbol": "BTCUSDT",            "level": "2",            "startUnit": "50000",            "endUnit": "200000",            "leverage": "100",            "keepMarginRate": "0.005"        }    ]}
```

 

### 返回参数 ​

| 返回字段 | 参数类型 | 字段说明 |
| --- | --- | --- |
| > > symbol | String | 币对名 |
| > > level | String | 阶梯档位 |
| > > startUnit | String | 价值下限 |
| > > endUnit | String | 价值上限 |
| > > leverage | String | 杠杆倍数 |
| > > keepMarginRate | String | 维持保证金率，持仓档位对应的数值，当仓位的保证金率小于维持保证金率时，将会触发强制减仓或爆仓 |

### 您的阅读体验如何？

★

★

★

★

★

反馈建议