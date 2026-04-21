[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 用户手续费率(USER_DATA)

## 接口描述 ​

获取用户手续费率.

## HTTP请求 ​

GET /eapi/v1/commission

## 请求权重 ​

5

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

## 响应示例 ​

```codeBlockLines_aHhF
{    "commissions": [        {            "underlying": "BTCUSDT",            "makerFee": "0.000240",            "takerFee": "0.000240"        },        {            "underlying": "ETHUSDT",            "makerFee": "0.000240",            "takerFee": "0.000240"        },        {            "underlying": "BNBUSDT",            "makerFee": "0.000240",            "takerFee": "0.000240"        },        {            "underlying": "SOLUSDT",            "makerFee": "0.000240",            "takerFee": "0.000240"        },        {            "underlying": "XRPUSDT",            "makerFee": "0.000240",            "takerFee": "0.000240"        },        {            "underlying": "DOGEUSDT",            "makerFee": "0.000240",            "takerFee": "0.000240"        }    ]}
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例