[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 查询用户CM手续费率(USER_DATA)

## 接口描述 ​

查询用户CM手续费率

## HTTP请求 ​

GET / papi/v1/cm/commissionRate

## 请求权重 ​

20

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| symbol | STRING | YES |  |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

## 响应示例 ​

```codeBlockLines_aHhF
{    "symbol": "BTCUSD_PERP",    "makerCommissionRate": "0.00015",  // 0.015%    "takerCommissionRate": "0.00040"   // 0.040%}
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例