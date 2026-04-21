[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 合约持仓量

## 接口描述 ​

获取期权持仓量。

## HTTP请求 ​

GET /eapi/v1/openInterest

## 请求权重 ​

0

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| underlyingAsset | STRING | YES | 标的资产，如ETH或BTC |
| expiration | STRING | YES | 到期日，如221225 |

## 响应示例 ​

```codeBlockLines_aHhF
[    {        "symbol": "ETH-221119-1175-P",        "sumOpenInterest": "4.01",        "sumOpenInterestUsd": "4880.2985615624",        "timestamp": "1668754020000"    }]
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例