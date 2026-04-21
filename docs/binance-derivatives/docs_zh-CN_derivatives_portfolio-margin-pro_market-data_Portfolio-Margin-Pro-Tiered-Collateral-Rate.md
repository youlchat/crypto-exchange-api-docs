[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 统一账户专业版资产阶梯质押率(USER_DATA)

## 接口描述 ​

统一账户专业版资产阶梯质押率

## HTTP请求 ​

GET /sapi/v2/portfolio/collateralRate

## 请求权重(IP) ​

50

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

## 响应示例 ​

```codeBlockLines_aHhF
[    {        "asset": "BNB",        "collateralInfo": [            {            "tierFloor": "0.0000",            "tierCap": "1000.0000",            "collateralRate": "1.0000",            "cum":"0.0000"   //账户权益计算速算数            },            {            "tierFloor": "1000.0000",            "tierCap": "2000.0000",            "collateralRate": "0.9000",            "cum":"0.0000"            }        ]    },    {        "asset": "USDT",        "collateralInfo": [            {                "tierFloor": "0.0000",                "tierCap": "1000.0000",                "collateralRate": "1.0000",                "cum":"0.0000"            },            {                "tierFloor": "1000.0000",                "tierCap": "2000.0000",                "collateralRate": "0.9999",                "cum":"0.0000"            }        ]    }]
```

 

- 接口描述
- HTTP请求
- 请求权重(IP)
- 请求参数
- 响应示例