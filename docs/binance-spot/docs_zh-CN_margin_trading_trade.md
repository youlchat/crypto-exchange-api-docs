[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 获取账户强制平仓记录(USER_DATA)

## 接口描述 ​

获取账户强制平仓记录

## HTTP请求 ​

GET /sapi/v1/margin/forceLiquidationRec

## 请求权重 ​

1(IP)

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| startTime | LONG | NO |  |
| endTime | LONG | NO |  |
| isolatedSymbol | STRING | NO |  |
| current | LONG | NO | 当前查询页。 开始值 1. 默认:1 |
| size | LONG | NO | 默认:10 最大:100 |
| recvWindow | LONG | NO | 赋值不能大于 60000 |
| timestamp | LONG | YES |  |

- 响应返回为降序排列。

## 响应示例 ​

```codeBlockLines_aHhF
{      "rows": [          {              "avgPrice": "0.00388359",              "executedQty": "31.39000000",              "orderId": 180015097,              "price": "0.00388110",              "qty": "31.39000000",              "side": "SELL",              "symbol": "BNBBTC",              "timeInForce": "GTC",              "isIsolated": true,              "updatedTime": 1558941374745          }      ],      "total": 1  }
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例