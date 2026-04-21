[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 查询统一账户资产价格指数(MARKET_DATA)

## 接口描述 ​

查询统一账户资产价格指数

## HTTP请求 ​

GET /sapi/v1/portfolio/asset-index-price

## 请求权重(IP) ​

传asset为 1 或不传asset 50

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| asset | STRING | NO |  |

## 响应示例 ​

```codeBlockLines_aHhF
[   {       "asset": "BTC",       "assetIndexPrice": "28251.9136906",  //USD价格指数       "time": 1683518338121   }]
```

 

- 接口描述
- HTTP请求
- 请求权重(IP)
- 请求参数
- 响应示例