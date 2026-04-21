[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 条件单撤销订单 (TRADE)

## 接口描述 ​

撤销条件订单

## 方式 ​

algoOrder.cancel

## 请求 ​

```codeBlockLines_aHhF
{   	"id": "5633b6a2-90a9-4192-83e7-925c90b6a2fd",    "method": "algoOrder.cancel",     "params": {       "apiKey": "HsOehcfih8ZRxnhjp2XjGXhsOBd6msAhKz9joQaWwZ7arcJTlD2hGOGQj1lGdTjR",       "algoId": 283194212,       "clientAlgoId": "DolwRKnQNjoc1E9Bbh03ER",      "timestamp": 1703439070722,       "signature": "b09c49815b4e3f1f6098cd9fbe26a933a9af79803deaaaae03c29f719c08a8a8"     }}
```

 

## 请求权重 ​

1

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| algoId | LONG | NO | 系统订单号 |
| clientAlgoId | STRING | NO | 用户自定义的订单号 |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

> - algoId 与 clientAlgoId 必须至少发送一个

## 响应示例 ​

```codeBlockLines_aHhF
{  "id": "unique-cancel-request-id-5678",  "status": 200,  "result": {    "algoId": 2000000002162519,    "clientAlgoId": "rDMG8WSde6LkyMNtk6s825",    "code": "200",    "msg": "success"  },  "rateLimits": [    {      "rateLimitType": "REQUEST_WEIGHT",      "interval": "MINUTE",      "intervalNum": 1,      "limit": 2400,      "count": 6    }  ]}
```

 

- 接口描述
- 方式
- 请求
- 请求权重
- 请求参数
- 响应示例