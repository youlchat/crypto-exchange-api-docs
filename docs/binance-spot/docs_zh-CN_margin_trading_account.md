[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# 调整全仓最大杠杆 (USER_DATA)

## 接口描述 ​

调整全仓最大杠杆倍数

## HTTP请求 ​

POST /sapi/v1/margin/max-leverage

## 请求权重(UID) ​

3000

访问限制

1次/分钟/IP

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| maxLeverage | Integer | YES | 只能调整3, 5 , 或者 10。举例: maxLeverage = 5 或者3是选择全仓Classic模式； maxLeverage=10 是选择切换成全仓 Pro 模式下的10倍杠杆 或者 20倍杠杆（在合规允许的情况下）。 |

- 当前的风险率需要大于调整后的初始风险率，3x的初始风险率是1.5，5x的初始风险率是1.25，关于在Classic模式(3x, 5x) 和Pro模式(10x, 20x)之间的切换条件请参考 FAQ 。

## 响应示例 ​

```codeBlockLines_aHhF
{    "success": true}
```

 

- 接口描述
- HTTP请求
- 请求权重(UID)
- 请求参数
- 响应示例