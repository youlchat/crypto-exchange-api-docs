[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 调整逐仓保证金 (TRADE)

## 接口描述 ​

针对逐仓模式下的仓位,调整其逐仓保证金资金。

## HTTP请求 ​

POST /dapi/v1/positionMargin

## 请求权重 ​

1

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| symbol | STRING | YES | 交易对 |
| positionSide | ENUM | NO | 持仓方向,单向持仓模式下非必填,默认且仅可填 BOTH ;在双向持仓模式下必填,且仅可选择 LONG 或 SHORT |
| amount | DECIMAL | YES | 保证金资金 |
| type | INT | YES | 调整方向 1: 增加逐仓保证金,2: 减少逐仓保证金 |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

> - 只针对逐仓 symbol 与 positionSide(如有)

## 响应示例 ​

```codeBlockLines_aHhF
{	"amount": 100.0,  	"code": 200,  	"msg": "Successfully modify position margin.",  	"type": 1}
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例