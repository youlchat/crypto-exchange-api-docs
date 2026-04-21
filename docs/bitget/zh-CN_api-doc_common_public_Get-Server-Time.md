[跳到主要内容](#__docusaurus_skipToContent_fallback)

# 获取服务器时间

限速规则 20次/1s (IP)

### 描述 ​

获取服务器时间，时间格式为Unix毫秒时间戳

### HTTP请求 ​

- GET /api/v2/public/time

请求示例

```codeBlockLines_M058
curl "https://api.bitget.com/api/v2/public/time"
```

 

### 请求参数 ​

N/A

返回示例

```codeBlockLines_M058
{    "code": "00000",    "msg": "success",    "requestTime": 1688008631614,    "data": {        "serverTime": "1688008631614"    }}
```

 

### 返回参数 ​

| 返回字段 | 参数类型 | 字段说明 |
| --- | --- | --- |
| serverTime | String | 服务器时间，Unix毫秒时间戳，例如1690196141868 |

### 您的阅读体验如何？

★

★

★

★

★

反馈建议