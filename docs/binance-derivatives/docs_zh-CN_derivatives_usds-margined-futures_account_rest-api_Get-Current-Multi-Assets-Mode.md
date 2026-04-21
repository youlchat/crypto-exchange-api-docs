[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 查询联合保证金模式(USER_DATA)

## 接口描述 ​

查询用户目前在 所有symbol 合约上的联合保证金模式。

## HTTP请求 ​

GET /fapi/v1/multiAssetsMargin

## 请求权重 ​

30

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

## 响应示例 ​

```codeBlockLines_aHhF
{	"multiAssetsMargin": true // "true": 联合保证金模式开启；"false": 联合保证金模式关闭}
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例