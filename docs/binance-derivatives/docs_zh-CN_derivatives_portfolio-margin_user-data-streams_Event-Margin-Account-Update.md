[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 杠杆账户更新事件

## 事件描述 ​

每当帐户余额发生更改时，都会发送一个事件 outboundAccountPosition ，其中包含可能由生成余额变动的事件而变动的资产。

## 事件类型 ​

outboundAccountPosition

## 响应示例 ​

```codeBlockLines_aHhF
{  "e": "outboundAccountPosition", // 事件类型  "E": 1564034571105,             // 事件时间  "u": 1564034571073,             // 账户末次更新时间戳  "U": 1027053479517,             // 时间更新ID  "B": [                          // 余额    {      "a": "ETH",                 // 资产名称      "f": "10000.000000",        // 可用余额      "l": "0.000000"             // 冻结余额    }  ]}
```

 

- 事件描述
- 事件类型
- 响应示例