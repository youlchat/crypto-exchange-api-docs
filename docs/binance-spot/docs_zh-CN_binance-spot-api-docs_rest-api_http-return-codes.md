[跳到主要内容](#__docusaurus_skipToContent_fallback)

- HTTP 4XX 错误码用于指示错误的请求内容、行为、格式。问题在于请求者。
- HTTP 403 错误码表示违反WAF限制(Web应用程序防火墙)。详情请参见 https://www.binance.com/zh-CN/support/faq/detail/360004492232 。
- HTTP 409 错误码表示重新下单(cancelReplace)的请求部分成功。(比如取消订单失败，但是下单成功了)
- HTTP 429 错误码表示警告访问频次超限，即将被封IP。
- HTTP 418 表示收到429后继续访问，于是被封了。
- HTTP 5XX 错误码用于指示Binance服务侧的问题。