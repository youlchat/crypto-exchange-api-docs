[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 查询保险基金余额快照

## 接口描述 ​

查询保险基金余额快照

## HTTP请求 ​

GET /fapi/v1/insuranceBalance

## 请求权重 ​

1

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| symbol | STRING | NO | 交易对 |

## 响应示例 ​

传symbol

```codeBlockLines_aHhF
{   "symbols":[      "BNBUSDT",      "BTCUSDT",      "BTCUSDT_250627",      "BTCUSDT_250926",      "ETHBTC",      "ETHUSDT",      "ETHUSDT_250627",      "ETHUSDT_250926"   ],   "assets":[      {         "asset":"USDC",         "marginBalance":"299999998.6497832",         "updateTime":1745366402000      },      {         "asset":"USDT",         "marginBalance":"793930579.315848",         "updateTime":1745366402000      },      {         "asset":"BTC",         "marginBalance":"61.73143554",         "updateTime":1745366402000      },      {         "asset":"BNFCR",         "marginBalance":"633223.99396922",         "updateTime":1745366402000      }   ]}
```

 

> 或不传symbol

```codeBlockLines_aHhF
[   {      "symbols":[         "ADAUSDT",         "BCHUSDT",         "DOTUSDT",         "EOSUSDT",         "ETCUSDT",         "LINKUSDT",         "LTCUSDT",         "TRXUSDT",         "XLMUSDT",         "XMRUSDT",         "XRPUSDT"      ],      "assets":[         {            "asset":"USDT",            "marginBalance":"314151411.06482935",            "updateTime":1745366402000         }      ]   },   {      "symbols":[         "ACTUSDT",         "MUBARAKUSDT",         "OMUSDT",         "TSTUSDT"      ],      "assets":[         {            "asset":"USDT",            "marginBalance":"5166686.84431694",            "updateTime":1745366402000         }      ]   }]
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例