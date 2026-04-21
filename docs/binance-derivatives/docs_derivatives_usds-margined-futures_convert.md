[Skip to main content](#__docusaurus_skipToContent_fallback)

On this page

# List All Convert Pairs

## API Description ​

Query for all convertible token pairs and the tokens’ respective upper/lower limits

## HTTP Request ​

GET /fapi/v1/convert/exchangeInfo

## Request Weight ​

20(IP)

## Request Parameters ​

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| fromAsset | STRING | EITHER OR BOTH | User spends coin |
| toAsset | STRING | EITHER OR BOTH | User receives coin |

> - User needs to supply either or both of the input parameter
> - If not defined for both fromAsset and toAsset, only partial token pairs will be returned
> - Asset BNFCR is only available to convert for MICA region users.

## Response Example ​

```codeBlockLines_aHhF
[  {    "fromAsset":"BTC",    "toAsset":"USDT",    "fromAssetMinAmount":"0.0004",    "fromAssetMaxAmount":"50",    "toAssetMinAmount":"20",    "toAssetMaxAmount":"2500000"  }]
```

 

- API Description
- HTTP Request
- Request Weight
- Request Parameters
- Response Example