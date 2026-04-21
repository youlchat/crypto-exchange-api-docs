[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 查询账户最大可转出额度(USER_DATA)

## 接口描述 ​

查询账户最大可转出额度

## HTTP请求 ​

GET /papi/v1/margin/maxWithdraw

## 请求权重 ​

5

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| asset | STRING | YES |  |
| recvWindow | LONG | NO | 赋值不能超过 60000 |
| timestamp | LONG | YES |  |

## 响应示例 ​

```codeBlockLines_aHhF
{   "amount": "60" }
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例