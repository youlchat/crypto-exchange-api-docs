[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 深度信息

## 接口描述 ​

获取有限档订单薄信息

## 方式 ​

depth

注意： 响应消息不包含RPI订单，其不可见。

## 请求 ​

```codeBlockLines_aHhF
{    "id": "51e2affb-0aba-4821-ba75-f2625006eb43",    "method": "depth",    "params": {      "symbol": "BTCUSDT"    }}
```

 

## 请求权重 ​

| limit | 权重 |
| --- | --- |
| 5, 10, 20, 50 | 2 |
| 100 | 5 |
| 500 | 10 |
| 1000 | 20 |

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| symbol | STRING | YES | 交易对 |
| limit | INT | NO | 默认 500; 可选值:[5, 10, 20, 50, 100, 500, 1000] |

## 响应示例 ​

```codeBlockLines_aHhF
{  "id": "51e2affb-0aba-4821-ba75-f2625006eb43",  "status": 200,  "result": {    "lastUpdateId": 1027024,    "E": 1589436922972,   // 消息时间    "T": 1589436922959,   // 撮合引擎时间    "bids": [				// 买单      [        "4.00000000",     // 价格        "431.00000000"    // 数量      ]    ],    "asks": [				// 卖单      [        "4.00000200",		// 价格        "12.00000000"		// 数量      ]    ]  },  "rateLimits": [    {      "rateLimitType": "REQUEST_WEIGHT",      "interval": "MINUTE",      "intervalNum": 1,      "limit": 2400,      "count": 5    }  ]}
```

 

- 接口描述
- 方式
- 请求
- 请求权重
- 请求参数
- 响应示例