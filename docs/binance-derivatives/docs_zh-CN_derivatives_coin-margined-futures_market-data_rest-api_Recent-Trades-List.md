[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 近期成交(归集)

## 接口描述 ​

获取近期订单簿成交

## HTTP请求 ​

GET /dapi/v1/trades

## 请求权重 ​

5

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| symbol | STRING | YES | 交易对 |
| limit | INT | NO | 默认 500; 最大 1000. |

> - 仅返回订单簿成交，即不会返回保险基金和自动减仓(ADL)成交

## 响应示例 ​

```codeBlockLines_aHhF
[  {    id: 28457, // 成交ID    price: "9635.0", // 成交价格    qty: "1", // 成交量(张数)    baseQty: "0.01037883", // 成交额(标的数量)    time: 1591250192508, // 时间    isBuyerMaker: true, // 买方是否为挂单方  },]
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例