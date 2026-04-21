[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 杠杆倍数等账户配置更新推送

## 事件描述 ​

当账户配置发生变化时会推送此类事件类型统一为 ACCOUNT_CONFIG_UPDATE 当交易对杠杆倍数发生变化时推送消息体会包含对象 ac 表示交易对账户配置，其中 s 代表具体的交易对， l 代表杠杆倍数

## 事件类型 ​

ACCOUNT_CONFIG_UPDATE

## 响应示例 ​

```codeBlockLines_aHhF
{    "e":"ACCOUNT_CONFIG_UPDATE",       // 事件类型    "E":1611646737479,		           // 事件时间    "T":1611646737476,		           // 撮合时间    "ac":{								    "s":"BTCUSD_PERP",				   // 交易对    "l":25						       // 杠杆倍数    }}  
```

 

- 事件描述
- 事件类型
- 响应示例