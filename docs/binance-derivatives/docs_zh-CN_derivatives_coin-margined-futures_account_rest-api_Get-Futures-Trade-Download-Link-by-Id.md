[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 通过下载Id获取合约交易历史下载链接 (USER_DATA)

## 接口描述 ​

通过下载Id获取合约交易历史下载链接

## HTTP请求 ​

GET /dapi/v1/trade/asyn/id

## 请求权重 ​

5

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| downloadId | STRING | YES | 通过下载id 接口获取 |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

> - 下载链接有效期：24小时。

## 响应示例 ​

> 响应:

```codeBlockLines_aHhF
{	"downloadId":"545923594199212032", // 下载Id  	"status":"completed",     // 状态，枚举类型：completed 已完成，processing 处理中  	"url":"www.binance.com",  // 适配该笔ID请求的下载链接         	"notified":true,          // 忽略  	"expirationTimestamp":1645009771000,  // 晚于该时间戳之后链接将自动失效  	"isExpired":null,}
```

 

> 或 (服务器仍在处理中会返回)

```codeBlockLines_aHhF
{	"downloadId":"545923594199212032",  	"status":"processing",  	"url":"",   	"notified":false,  	"expirationTimestamp":-1  	"isExpired":null, 	}
```

 

- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例