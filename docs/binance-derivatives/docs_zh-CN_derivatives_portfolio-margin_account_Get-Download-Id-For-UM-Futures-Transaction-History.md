[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 获取UM合约资金流水历史下载Id(USER_DATA)

## 接口描述 ​

获取UM合约资金流水历史下载Id

## HTTP请求 ​

GET papi/v1/um/income/asyn

## 请求权重 ​

1500

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| startTime | LONG | YES | 起始时间，ms格式时间戳 |
| endTime | LONG | YES | 结束时间，ms格式时间戳 |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

> - 存在每月5次的请求限制，网页端和Rest接口下载次数共用。
> - startTime 与 endTime 间隔不能超过1年

## 响应示例 ​

```codeBlockLines_aHhF
{	"avgCostTimestampOfLast30d":7241837, //过去30天平均数据下载时间  	"downloadId":"546975389218332672",   //下载Id}
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例