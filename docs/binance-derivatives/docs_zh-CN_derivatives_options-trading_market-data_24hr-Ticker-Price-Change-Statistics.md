[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 24hr价格变动情况

## 接口描述 ​

24小时期权价格变动

## HTTP请求 ​

GET /eapi/v1/ticker

## 请求权重 ​

5

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| symbol | STRING | NO | 交易对 |

> - 不发送交易对参数，则会返回所有交易对信息

## 响应示例 ​

```codeBlockLines_aHhF
[  {    "symbol": "BTC-200730-9000-C",    "priceChange": "-16.2038",        //24小时价格变动    "priceChangePercent": "-0.0162",  //24小时价格变动百分比    "lastPrice": "1000",              //最近一次成交价    "lastQty": "1000",                //最近一次成交额    "open": "1016.2038",              //24小时内第一次成交的价格    "high": "1016.2038",              //24小时最高价    "low": "0",                       //24小时最低价    "volume": "5",                    //成交额    "amount": "1",                    //成交量    "bidPrice":"999.34",              //最优买价    "askPrice":"1000.23",             //最优卖价    "openTime": 1592317127349,        //24小时内，第一笔交易的发生时间    "closeTime": 1592380593516,       //24小时内，最后一笔交易的发生时间    "firstTradeId": 1,                //首笔成交ID    "tradeCount": 5,                  //成交笔数    "strikePrice": "9000",            //行权价    "exercisePrice": "3000.3356"      //行权前半小时返回预估结算价，其他时刻返回指数价格  }]
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例