[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 查询用户下单限频 (USER_DATA)

## 接口描述 ​

查询用户下单限频

## HTTP请求 ​

GET /fapi/v1/rateLimit/order

## 请求权重 ​

1

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

## 响应示例 ​

```codeBlockLines_aHhF
[  {    "rateLimitType": "ORDERS",    "interval": "SECOND",    "intervalNum": 10,    "limit": 10000,  },  {    "rateLimitType": "ORDERS",    "interval": "MINUTE",    "intervalNum": 1,    "limit": 20000,  }]
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例