[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 季度合约历史结算价

## 接口描述 ​

返回季度合约历史结算价

## HTTP请求 ​

GET /futures/data/delivery-price

## 请求权重 ​

0

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| pair | STRING | YES | 如BTCUSDT |

## 响应示例 ​

> 响应:

```codeBlockLines_aHhF
[    {        "deliveryTime": 1695945600000,        "deliveryPrice": 27103.00000000    },    {        "deliveryTime": 1688083200000,        "deliveryPrice": 30733.60000000    },    {        "deliveryTime": 1680220800000,        "deliveryPrice": 27814.20000000    },    {        "deliveryTime": 1648166400000,        "deliveryPrice": 44066.30000000    }]
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例