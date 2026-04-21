[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 查询订单修改历史(USER_DATA)

## 接口描述 ​

查询订单修改历史

## HTTP请求 ​

GET /dapi/v1/orderAmendment

## 请求权重 ​

1

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| symbol | STRING | YES | 交易对 |
| orderId | LONG | NO | 系统订单号 |
| origClientOrderId | STRING | NO | 用户自定义的订单号 |
| startTime | LONG | NO | 起始时间 |
| endTime | LONG | NO | 结束时间 |
| limit | INT | NO | 返回的结果集数量 默认值:50 最大值:100 |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

> - 至少需要发送 orderId 与 origClientOrderId 中的一个，同时发送则以 orderId 为准
> - 接口仅保留最近三个月订单修改历史

## 响应示例 ​

```codeBlockLines_aHhF
[    {        "amendmentId": 5363,	// 修改记录号        "symbol": "BTCUSD_PERP",        "pair": "BTCUSD",        "orderId": 20072994037,        "clientOrderId": "LJ9R4QZDihCaS8UAOOLpgW",        "time": 1629184560899,	// 修改时间        "amendment": {            "price": {                "before": "30004",                "after": "30003.2"            },            "origQty": {                "before": "1",                "after": "1"            },            "count": 3	// 修改记数，代表该修改记录是这笔订单第几次修改        }    },    {        "amendmentId": 5361,        "symbol": "BTCUSD_PERP",        "pair": "BTCUSD",        "orderId": 20072994037,        "clientOrderId": "LJ9R4QZDihCaS8UAOOLpgW",        "time": 1629184533946,        "amendment": {            "price": {                "before": "30005",                "after": "30004"            },            "origQty": {                "before": "1",                "after": "1"            },            "count": 2        }    },    {        "amendmentId": 5325,        "symbol": "BTCUSD_PERP",        "pair": "BTCUSD",        "orderId": 20072994037,        "clientOrderId": "LJ9R4QZDihCaS8UAOOLpgW",        "time": 1629182711787,        "amendment": {            "price": {                "before": "30002",                "after": "30005"            },            "origQty": {                "before": "1",                "after": "1"            },            "count": 1        }    }]
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例