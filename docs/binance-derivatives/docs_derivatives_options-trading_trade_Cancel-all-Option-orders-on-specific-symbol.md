[Skip to main content](#__docusaurus_skipToContent_fallback)

On this page

# Cancel all Option orders on specific symbol (TRADE)

## API Description ​

Cancel all active order on a symbol.

## HTTP Request ​

DELETE /eapi/v1/allOpenOrders

## Request Weight ​

5

## Request Parameters ​

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| symbol | STRING | YES | Option trading pair, e.g BTC-200730-9000-C |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

## Response Example ​

```codeBlockLines_aHhF
{  "code": "0",  "msg": "success"}
```

 

- API Description
- HTTP Request
- Request Weight
- Request Parameters
- Response Example