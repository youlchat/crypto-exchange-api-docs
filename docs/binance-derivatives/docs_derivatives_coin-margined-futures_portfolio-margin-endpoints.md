[Skip to main content](#__docusaurus_skipToContent_fallback)

On this page

# Classic Portfolio Margin Account Information (USER_DATA)

## API Description ​

Get Classic Portfolio Margin current account information.

## HTTP Request ​

GET /dapi/v1/pmAccountInfo

## Request Weight(IP) ​

5

## Request Parameters ​

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| asset | STRING | YES |  |
| recvWindow | LONG | NO |  |

> - maxWithdrawAmount is for asset transfer out to the spot wallet.

## Response Example ​

```codeBlockLines_aHhF
{    "maxWithdrawAmountUSD": "25347.92083245",   // Classic Portfolio margin maximum virtual amount for transfer out in USD    "asset": "BTC",            // asset name    "maxWithdrawAmount": "1.33663654",        // maximum amount for transfer out}
```

 

- API Description
- HTTP Request
- Request Weight(IP)
- Request Parameters
- Response Example