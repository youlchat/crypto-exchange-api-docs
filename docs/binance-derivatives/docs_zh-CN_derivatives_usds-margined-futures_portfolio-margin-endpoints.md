[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

## 查询经典统一账户账户信息 (USER_DATA) ​

## 接口描述 ​

查询经典统一账户当前账户信息

## HTTP请求 ​

GET /fapi/v1/pmAccountInfo

## 请求权重 ​

5

## 请求参数 ​

| 名称 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| asset | STRING | YES |  |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

> - 最大可转出余额指可以转出到现货钱包到金额。

## 响应示例 ​

```codeBlockLines_aHhF
{    "maxWithdrawAmountUSD": "1627523.32459208",   //经典统一账户以USD计价的最大可转出余额    "asset": "BTC",            // 资产    "maxWithdrawAmount": "27.43689636",        //最大可转出余额}
```

 

- 查询经典统一账户账户信息 (USER_DATA)
- 接口描述
- HTTP请求
- 请求权重
- 请求参数
- 响应示例