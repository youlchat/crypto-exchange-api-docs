[Skip to main content](#__docusaurus_skipToContent_fallback)

On this page

# Query Portfolio Margin Asset Index Price (MARKET_DATA)

## API Description ​

Query Portfolio Margin Asset Index Price

## HTTP Request ​

GET /sapi/v1/portfolio/asset-index-price

## Request Weight(IP) ​

1 if send asset or 50 if not send asset

## Request Parameters ​

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| asset | STRING | NO |  |

## Response Example ​

```codeBlockLines_aHhF
[   {       "asset": "BTC",       "assetIndexPrice": "28251.9136906",  // in USD       "time": 1683518338121   }]
```

 

- API Description
- HTTP Request
- Request Weight(IP)
- Request Parameters
- Response Example