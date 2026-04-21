[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 基差

## 接口描述 ​

查询期货基差

## HTTP请求 ​

GET /futures/data/basis

## 请求权重 ​

0

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| pair | STRING | YES | BTCUSDT |
| contractType | ENUM | YES | CURRENT_QUARTER, NEXT_QUARTER, PERPETUAL |
| period | ENUM | YES | "5m","15m","30m","1h","2h","4h","6h","12h","1d" |
| limit | LONG | NO | Default 30,Max 500 |
| startTime | LONG | NO |  |
| endTime | LONG | NO |  |

> - 若无 startime 和 endtime 限制， 则默认返回当前时间往前的limit值
> - 仅支持最近30天的数据

## 响应示例 ​

```codeBlockLines_aHhF
[      {        "indexPrice": "34400.15945055",        "contractType": "PERPETUAL",        "basisRate": "0.0004",        "futuresPrice": "34414.10",        "annualizedBasisRate": "",        "basis": "13.94054945",        "pair": "BTCUSDT",        "timestamp": 1698742800000    }]
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例