[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# BNB划转(TRADE)

## 接口描述 ​

从PM钱包划转BNB到UM钱包

## HTTP请求 ​

POST /papi/v1/bnb-transfer

## 请求权重(IP) ​

750

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| amount | DECIMAL | YES |  |
| transferSide | STRING | YES | "TO_UM","FROM_UM" |
| recvWindow | LONG | NO | 赋值不能超过 60000 |
| timestamp | LONG | YES |  |

> - 本接口每10分钟只能调用10次（时间滚动计算）

## 响应示例 ​

```codeBlockLines_aHhF
{    //transaction id    "tranId": 100000001}  
```

 

- 接口描述
- HTTP请求
- 请求权重(IP)
- 请求参数
- 响应示例