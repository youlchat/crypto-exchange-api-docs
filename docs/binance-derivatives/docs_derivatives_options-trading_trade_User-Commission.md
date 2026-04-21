[Skip to main content](#__docusaurus_skipToContent_fallback)

On this page

# User Commission (USER_DATA)

## API Description ​

Get account commission.

## HTTP Request ​

GET /eapi/v1/commission

## Request Weight ​

5

## Request Parameters ​

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| recvWindow | LONG | NO |  |
| timestamp | LONG | YES |  |

## Response Example ​

```codeBlockLines_aHhF
{    "commissions": [        {            "underlying": "BTCUSDT",            "makerFee": "0.000240",            "takerFee": "0.000240"        },        {            "underlying": "ETHUSDT",            "makerFee": "0.000240",            "takerFee": "0.000240"        },        {            "underlying": "BNBUSDT",            "makerFee": "0.000240",            "takerFee": "0.000240"        },        {            "underlying": "SOLUSDT",            "makerFee": "0.000240",            "takerFee": "0.000240"        },        {            "underlying": "XRPUSDT",            "makerFee": "0.000240",            "takerFee": "0.000240"        },        {            "underlying": "DOGEUSDT",            "makerFee": "0.000240",            "takerFee": "0.000240"        }    ]}
```

 

- API Description
- HTTP Request
- Request Weight
- Request Parameters
- Response Example