[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# CM账户成交历史(USER_DATA)

## 接口描述 ​

获取CM成交历史

## HTTP请求 ​

GET /papi/v1/cm/userTrades

## 请求权重 ​

传symbol 20 传pairs 40

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| symbol | STRING | NO |  |
| pair | STRING | NO |  |
| startTime | LONG | NO |  |
| endTime | LONG | NO |  |
| fromId | LONG | NO | 返回该fromId及之后的成交,缺省返回最近的成交,仅支持配合symbol使用 |
| limit | INT | NO | 返回的结果集数量 默认值:50 最大值:1000 |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

> - symbol 或 pair 其中一个必传
> - symbol 或 pair 不能同时传
> - fromId 或 pair 不能同时传
> - orderId 必须和 symbol 一起提供
> - 如果传 pair ，该 pair 的所有交易对会被返回
> - 参数 fromId 不能和 startTime 或 endTime 一起发送
> - 如果 startTime 和 endTime 均未发送, 只会返回最近24小时的数据。
> - startTime 和 endTime 的最大间隔为24小时。

## 响应示例 ​

```codeBlockLines_aHhF
[    {        'symbol': 'BTCUSD_200626',        'id': 6,        'orderId': 28,        'pair': 'BTCUSD',        'side': 'SELL',        'price': '8800',        'qty': '1',        'realizedPnl': '0',        'marginAsset': 'BTC',        'baseQty': '0.01136364',        'commission': '0.00000454',        'commissionAsset': 'BTC',        'time': 1590743483586,        'positionSide': 'BOTH',        'buyer': false,        'maker': false    }]
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例