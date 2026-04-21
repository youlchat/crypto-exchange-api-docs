[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 查询下小时预估利率 (USER_DATA)

## 接口描述 ​

查询用户币种下小时预估利率

## HTTP请求 ​

GET /sapi/v1/margin/next-hourly-interest-rate

## 请求权重(IP) ​

100

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| assets | String | YES | 资产列表，以逗号分隔，最多20个 |
| isIsolated | Boolean | YES | 是否逐仓杠杆，"TRUE", "FALSE" |

## 响应示例 ​

```codeBlockLines_aHhF
[    {        "asset": "BTC",        "nextHourlyInterestRate": "0.00000571"    },    {        "asset": "ETH",        "nextHourlyInterestRate": "0.00000578"    }]
```

 

- 接口描述
- HTTP请求
- 请求权重(IP)
- 请求参数
- 响应示例