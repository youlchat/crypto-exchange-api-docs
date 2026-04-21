[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# BNB划转(USER_DATA)

## 接口描述 ​

BNB在杠杆账户和USD-M期货账户划转

## HTTP请求 ​

POST /sapi/v1/portfolio/bnb-transfer

## 请求权重(IP) ​

1500

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| amount | DECIMAL | YES |  |
| transferSide | STRING | YES | "TO_UM","FROM_UM" |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

> - 本接口每10分钟仅可以调用2次

## 响应示例 ​

```codeBlockLines_aHhF
{     "tranId": 100000001} 
```

 

- 接口描述
- HTTP请求
- 请求权重(IP)
- 请求参数
- 响应示例