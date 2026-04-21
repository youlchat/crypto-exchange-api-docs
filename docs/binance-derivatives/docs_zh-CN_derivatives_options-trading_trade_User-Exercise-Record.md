[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 用户行权历史(USER_DATA)

## 接口描述 ​

获取用户行权历史.

## HTTP请求 ​

GET /eapi/v1/exerciseRecord

## 请求权重 ​

5

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| symbol | STRING | NO | 交易对如 BTC-200730-9000-C |
| startTime | LONG | NO | 起始时间如1593511200000 |
| endTime | LONG | NO | 结束时间如1593512200000 |
| limit | INT | NO | 默认1000, 最大1000 |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

## 响应示例 ​

```codeBlockLines_aHhF
[    {        "id": "1125899906842624042",                "currency": "USDT",                  // 结算资产        "symbol": "BTC-220721-25000-C",      // 交易对        "exercisePrice": "25000.00000000",   // 行权价        "quantity": "1.00000000",            // 数量        "amount": "0.00000000",              // 金额        "fee": "0.00000000",                 // 手续费        "createDate": 1658361600000,         // 行权时间        "priceScale": 2,                     // 价格精度        "quantityScale": 2,                  // 数量精度        "optionSide": "CALL",                // 期权种类        "positionSide": "LONG",              // 仓位方向        "quoteAsset": "USDT"                 // 报价资产    }] 
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例