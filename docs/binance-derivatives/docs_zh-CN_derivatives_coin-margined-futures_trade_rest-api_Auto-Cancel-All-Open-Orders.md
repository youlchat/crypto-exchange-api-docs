[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 倒计时撤销所有订单 (TRADE)

## 接口描述 ​

倒计时撤销所有订单。该接口可以被用于确保在发生故障时撤销指定symbol上的所有挂单。 在使用这个功能时,接口应像心跳一样在倒计时内被反复调用,以便可以取消既有的倒计时并开始新的倒数计时设置。系统会 大约每10毫秒 检查一次所有倒计时情况,因此请注意,使用此功能时应考虑足够的冗余。  我们不建议将倒记时设置得太精确或太小。

- 用法示例：

> 以30s的间隔重复此接口,每次倒计时countdownTime设置为120000(120s)。  如果在120秒内未再次调用此接口,则您指定symbol上的所有挂单都会被自动撤销。  如果在120秒内以将countdownTime设置为0,则倒数计时器将终止,自动撤单功能取消。

## HTTP请求 ​

POST /dapi/v1/countdownCancelAll

权重: 10

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| symbol | STRING | YES |  |
| countdownTime | LONG | YES | 倒计时。 1000 表示 1 秒； 0 表示取消倒计时撤单功能。 |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

## 响应示例 ​

```codeBlockLines_aHhF
{	"symbol": "BTCUSD_200925", 	"countdownTime": "100000"}
```

 

- 接口描述
- HTTP请求
- 请求参数
- 响应示例