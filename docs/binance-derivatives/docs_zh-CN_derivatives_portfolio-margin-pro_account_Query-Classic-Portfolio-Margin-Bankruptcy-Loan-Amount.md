[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 查询统一账户专业版穿仓借贷金额 (USER_DATA)

## 接口描述 ​

查询统一账户专业版穿仓借贷金额

## HTTP请求 ​

GET /sapi/v1/portfolio/pmLoan

## 请求权重(UID) ​

500

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

> - 如果不存在统一账户专业版穿仓负债，amount显示为0

## 响应示例 ​

```codeBlockLines_aHhF
{   "asset": "BUSD",      "amount":  "579.45", // 统一账户用户强平穿仓负债，单位为BUSD}
```

 

- 接口描述
- HTTP请求
- 请求权重(UID)
- 请求参数
- 响应示例