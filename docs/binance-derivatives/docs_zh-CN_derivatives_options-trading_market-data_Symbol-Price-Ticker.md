[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 标的指数价格

## 接口描述 ​

返回指数价格

## HTTP请求 ​

GET /eapi/v1/index

## 请求权重 ​

1

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| underlying | STRING | YES | 现货交易对如BTCUSDT |

## 响应示例 ​

```codeBlockLines_aHhF
{   "time": 1656647305000,   "indexPrice": "105917.75" // 指数价格}
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例